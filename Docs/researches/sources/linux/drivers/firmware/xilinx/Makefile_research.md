# Research: sources/linux/drivers/firmware/xilinx/Makefile

## Purpose
This Makefile selects the Xilinx/AMD firmware driver objects built for ZynqMP firmware support and optional firmware debug support.

## Important APIs and Data Structures
- `obj-$(CONFIG_ZYNQMP_FIRMWARE)` adds `zynqmp.o`, `zynqmp-ufs.o`, and `zynqmp-crypto.o`.
- `obj-$(CONFIG_ZYNQMP_FIRMWARE_DEBUG)` adds `zynqmp-debug.o`.

## Control Flow
There is no runtime flow. During kbuild evaluation, enabled configuration symbols expand the corresponding `obj-*` variables into object lists for compilation and linkage.

## Dependencies
- Configuration symbols are defined in the adjacent `Kconfig`.
- `zynqmp-ufs.o` and `zynqmp-crypto.o` are built with the core firmware option because they export firmware helper calls layered on the main ZynqMP firmware invocation path.
- `zynqmp-debug.o` depends on the debug option, which itself requires the core firmware driver and debugfs.

## Integration Points
- The object list ties the helper files in this directory to the core ZynqMP firmware driver.
- Exported symbols from `zynqmp-crypto.c` and `zynqmp-ufs.c` become available whenever `CONFIG_ZYNQMP_FIRMWARE` is enabled.
- Debugfs initialization declarations in `zynqmp-debug.h` become backed by compiled code only when `CONFIG_ZYNQMP_FIRMWARE_DEBUG` is enabled.

## Risks
- Helper objects are always built with the core firmware option, so missing dependencies in crypto or UFS helpers can break otherwise unrelated ZynqMP firmware builds.
- Moving objects between config guards can change exported-symbol availability for client drivers.
- The file assumes the main `zynqmp.o` object exists elsewhere in the same directory and provides the underlying firmware invocation APIs.

## Test/Build Signals
- `CONFIG_ZYNQMP_FIRMWARE=y` or `m` should compile/link `zynqmp.o`, `zynqmp-ufs.o`, and `zynqmp-crypto.o` together.
- `CONFIG_ZYNQMP_FIRMWARE_DEBUG=y` should additionally compile `zynqmp-debug.o`.
- A minimal non-ZynqMP build should not include these objects.
