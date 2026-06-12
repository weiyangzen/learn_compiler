# Research: sources/linux/drivers/block/null_blk/Kconfig

## Purpose
`null_blk/Kconfig` defines the kernel configuration switches for the null block test driver and its optional fault-injection support.

## Important APIs/data structures
- `config BLK_DEV_NULL_BLK` declares the main tristate option for building the null test block driver.
- `select CONFIGFS_FS` forces in configfs support because the driver exposes configurable devices through configfs.
- `config BLK_DEV_NULL_BLK_FAULT_INJECTION` adds an optional boolean that enables fault-injection support for the driver.
- The fault-injection option depends on both `BLK_DEV_NULL_BLK` and `FAULT_INJECTION_CONFIGFS`.

## Control flow
- There is no runtime control flow here; the file controls which source files and code paths are compiled.
- Enabling `BLK_DEV_NULL_BLK` allows the driver core to be built and loaded.
- Enabling `BLK_DEV_NULL_BLK_FAULT_INJECTION` gates the extra module parameters and configfs fault controls referenced in `main.c`.

## Dependencies
- Depends on the Kconfig system.
- Pulls in `CONFIGFS_FS` automatically for the main driver.
- Fault injection depends on the kernel’s configfs-backed fault injection framework.

## Integration points
- Feeds directly into `null_blk/Makefile` object selection.
- Controls `#ifdef CONFIG_BLK_DEV_NULL_BLK_FAULT_INJECTION` regions in `null_blk/main.c`.
- Indirectly affects whether configfs-based null block devices can exist at runtime.

## Risks
- Misconfiguring the fault-injection dependency would compile references in `main.c` without the underlying framework.
- Because `CONFIGFS_FS` is selected implicitly, anyone enabling the driver also opts into configfs support; that coupling is intentional but important.

## Test/build signals
- Build signal is visibility of the `Null test block driver` option in kernel configuration and successful object selection in the Makefile.
- Runtime signal for the main option is the presence of the `null_blk` module/driver.
- Runtime signal for the fault-injection option is the presence of the related parameters and configfs fault features in the compiled driver.
