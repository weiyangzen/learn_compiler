# Research: sources/linux/drivers/accel/qaic/Makefile

## Purpose
This Makefile defines how the QAIC accelerator driver is assembled when `CONFIG_DRM_ACCEL_QAIC` is enabled.

## Important APIs/data structures
- Top-level object: `qaic.o`.
- Core object list: `mhi_controller.o`, `qaic_control.o`, `qaic_data.o`, `qaic_drv.o`, `qaic_ras.o`, `qaic_ssr.o`, `qaic_sysfs.o`, `qaic_timesync.o`, `sahara.o`.
- Optional object: `qaic_debugfs.o` gated by `CONFIG_DEBUG_FS`.

## Control flow
- No runtime logic exists; the file determines object composition for the QAIC driver.
- The build collects multiple transport, control, recovery, sysfs, and timesync pieces into one linked driver object.

## Dependencies
- Bound to `CONFIG_DRM_ACCEL_QAIC`.
- Optional dependency on `CONFIG_DEBUG_FS` for the debugfs component.

## Integration points
- Pairs with the QAIC `Kconfig` entry.
- Confirms that `mhi_controller.c` and `qaic.h` are only a subset of a larger QAIC driver split across several translation units.

## Risks
- Object-list drift can produce missing-symbol link failures when headers add declarations but the corresponding implementation file is not included here.
- Conditional debugfs inclusion means code in common headers must tolerate builds with and without that object.

## Test/build signals
- Primary signal is successful driver linkage into `qaic.o`/`qaic.ko`.
- A useful build matrix is QAIC enabled with and without `CONFIG_DEBUG_FS`.
