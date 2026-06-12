# Research: sources/linux/drivers/crypto/ccree/cc_debugfs.c

## Purpose
This file provides optional `debugfs` visibility into CryptoCell registers and per-device coherence state. It creates a global `ccree` root plus per-device debug directories exposing register sets that vary by hardware revision.

## Important APIs/Data Structures
- Global `cc_debugfs_dir`: root `debugfs` directory shared across devices.
- Static register tables:
  - `ver_sig_regs` for older signature/version registers.
  - `pid_cid_regs` for newer peripheral/component ID registers.
  - `debug_regs` for operational registers such as `HOST_IRR`, `HOST_IMR`, and `AXIM_CFG`.
- `cc_debugfs_global_init()` / `cc_debugfs_global_fini()`: module-level root directory lifecycle.
- `cc_debugfs_init()` / `cc_debugfs_fini()`: per-device setup and teardown.

## Control Flow
- Module init in `cc_driver.c` calls `cc_debugfs_global_init()` before registering the platform driver.
- Per-device probe calls `cc_debugfs_init()`, which allocates `debugfs_regset32` descriptors, creates a directory under the global root named after the platform device, and publishes `regs`, `version`, and `coherent` entries.
- The `version` entry switches between signature/version registers for hardware `<= CC_HW_REV_712` and PID/CID tables for newer hardware.
- Driver removal or probe failure paths call `cc_debugfs_fini()`, while module exit removes the global root.

## Dependencies
- Depends on `cc_driver.h` for register offsets, hardware-revision enums, and `struct cc_drvdata`.
- Uses `debugfs` infrastructure from `<linux/debugfs.h>` and `debugfs_regset32`.

## Integration Points
- Integrated directly into driver lifecycle in `cc_driver.c`.
- Exposes `drvdata->coherent`, helping operators correlate DMA/coherency-sensitive behavior seen elsewhere in the driver.

## Risks
- `ver_sig_regs` is mutable static storage; `cc_debugfs_init()` rewrites offsets based on the current device, so concurrent multi-device assumptions depend on identical old-revision layouts being safe.
- Debugfs is non-essential, so failures are intentionally tolerated in parts of setup; that can hide observability regressions without failing probe.

## Test/Build Signals
- Build signal: the file is compiled only when `CONFIG_DEBUG_FS` enables the real declarations in `cc_debugfs.h`.
- Runtime signal: successful setup creates `regs`, `version`, and `coherent` nodes under `debugfs`.
- Failure signal: only the first `devm_kzalloc()` is probe-fatal; lack of the optional `version` regset is explicitly tolerated.

