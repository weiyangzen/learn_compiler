# Research: sources/linux/drivers/net/wireless/ath/carl9170/Makefile

## Purpose
This Makefile composes the carl9170 driver object from its source files and conditionally adds debugfs support.

## Important APIs/Data Structures
- `carl9170-objs` lists the core object files: `main.o`, `usb.o`, `cmd.o`, `mac.o`, `phy.o`, `led.o`, `fw.o`, `tx.o`, and `rx.o`.
- `carl9170-$(CONFIG_CARL9170_DEBUGFS) += debug.o` adds debugfs support only when configured.
- `obj-$(CONFIG_CARL9170) += carl9170.o` connects the composite object to the kernel build system.

## Control Flow
There is no runtime control flow. Build-time symbol expansion decides whether `carl9170.o` is built and whether `debug.o` is linked into it.

## Dependencies
- Driven by the `CARL9170` and `CARL9170_DEBUGFS` Kconfig symbols.
- The listed objects are expected to provide the USB backend, command layer, MAC/PHY configuration, LED handling, firmware parsing/loading, TX, and RX logic.

## Integration Points
- Integrates the carl9170 directory with kbuild.
- The object composition means all core subsystems are linked into one driver module or built-in object.
- Debugfs code is isolated behind a Kconfig-controlled object.

## Risks
- `led.o` is always in the core object list even though LED behavior is conditionally compiled inside sources; build guards must be correct.
- Missing any core object from the list would produce link errors or runtime feature gaps.
- Debugfs-only symbols must not be referenced unconditionally when `CONFIG_CARL9170_DEBUGFS` is disabled.

## Test/Build Signals
- Build with `CONFIG_CARL9170=m` or `y` should produce the composite `carl9170` driver.
- Build with and without `CONFIG_CARL9170_DEBUGFS` should respectively include or omit `debug.o`.
- Link success confirms that the object list satisfies cross-file references for the selected configuration.
