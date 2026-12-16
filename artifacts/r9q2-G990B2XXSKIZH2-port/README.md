# r9q2-G990B2XXSKIZH2-port

**Device:** Samsung SM-G990B2 (Galaxy S21 FE 5G, Snapdragon 888 / SM8350)
**Firmware:** G990B2XXSKIZH2
**Kernel:** Linux 5.4.289-qgki-32192773-abG990B2XXSKIZH2
**Source:** Ported from hardware-proven ghostlock PR#425 (LIZH2)

## Requirements

- **Shizuku** (required): This payload uses tracefs for KASLR leak, which requires shell context. Start Shizuku via USB ADB before running the exploit.

## Build

```bash
make TARGET=r9q2-G990B2XXSKIZH2-port ANDROID_NDK_HOME=/path/to/ndk
```

## Artifacts

| File | SHA-256 | Size |
| --- | --- | --- |
| `cve-2026-43499-app.so` | `19e326471a7d8984953ef425263219f9cdf2bde605c0883ee539341268d242bf` | 135736 |
| `cve-2026-43499-root` | `6f86765f405d985e132f6bb9eb43f4d2d34d171da490dc310e4ac880f69f0273` | 27872 |

## Key Differences from r9q2-G990B2XXSKIZH2 (non-port)

| Aspect | Non-port (broken) | Port (this) |
|--------|-------------------|-------------|
| KASLR source | Pipe oracle (hits=0, broken) | Tracefs (proven) |
| APP_PHYS_P0_ORACLE | 1 (enabled, broken) | Not defined (dead code) |
| APP_CONTROLLED_MM_GROUP_RECLAIM | 1 (causes stalls) | Not used |
| APP_REQUIRE_FRESH_P0_SESSION | 1 | Not used |
| Pipe geometry | kmalloc-2k, 32 slots | kmalloc-1k, 16 slots |
| Requires Shizuku | No (but broken) | Yes |

## Offset Verification

All symbol offsets verified against KIZH2 `vmlinux.nm` (191376 symbols):
- Every code symbol matches LIZH2 exactly (binary-identical kernel)
- `worker_thread`: 0x002a5c18 → tracefs caller offset 0x002a5c80
- Runtime event ID detection added for `sched_blocked_reason`
- `PIPE_BUF_FLAG_CAN_MERGE = 0x00` (5.4 predates this flag)
- `KMALLOC_CGROUP_TYPE = 0`, `KMALLOC_CACHE_TYPES = 2` (arm64 no DMA zone)
