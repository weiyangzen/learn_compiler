# Research: sources/linux/drivers/accel/ivpu/ivpu_coredump.h

## Purpose
Declares the public coredump entry point for the IVPU driver and supplies a graceful fallback when `CONFIG_DEV_COREDUMP` is disabled.

## Important APIs/Data Structures
- `void ivpu_dev_coredump(struct ivpu_device *vdev);` is the exported crash-dump hook.
- The `#else` stub builds a `drm_printer` and calls `ivpu_fw_log_print(vdev, false, &p)` so failures still emit firmware logs without devcoredump support.

## Control Flow
Compile-time control flow selects one of two behaviors:
1. With `CONFIG_DEV_COREDUMP`, callers resolve to the real implementation in `ivpu_coredump.c`.
2. Without it, callers still invoke `ivpu_dev_coredump`, but the inline stub just prints firmware logs to the DRM log path.

## Dependencies
- Includes `drm_print.h`, `ivpu_drv.h`, and `ivpu_fw_log.h`.
- Depends on `ivpu_coredump.c` for the full implementation when enabled.

## Integration Points
- Used by failure paths such as firmware boot failure handling in `ivpu_drv.c`.
- Keeps higher-level reset and recovery code independent of whether devcoredump support is compiled in.

## Risks
- The fallback only preserves logs, not the larger memory-backed dump, so postmortem fidelity drops when `CONFIG_DEV_COREDUMP` is off.
- Callers may assume coredump persistence exists even though the stub only logs synchronously.

## Test/Build Signals
- Build signal is successful compilation in both config variants.
- Runtime signal is either a registered devcoredump blob or at least firmware log output on failure.
