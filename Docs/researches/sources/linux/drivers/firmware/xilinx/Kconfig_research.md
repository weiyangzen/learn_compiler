# Research: sources/linux/drivers/firmware/xilinx/Kconfig

## Purpose
This Kconfig file defines build-time options for Xilinx/AMD Zynq UltraScale+ MPSoC firmware drivers. It gates the core firmware interface and the optional debugfs PM API frontend behind `ARCH_ZYNQMP`.

## Important APIs and Data Structures
- `menu "Zynq MPSoC Firmware Drivers"` groups the firmware options and depends on `ARCH_ZYNQMP`.
- `CONFIG_ZYNQMP_FIRMWARE` enables the core firmware interface, defaults to yes on ZynqMP, and selects `MFD_CORE`.
- `CONFIG_ZYNQMP_FIRMWARE_DEBUG` enables debugfs firmware API access and depends on both the core firmware driver and `DEBUG_FS`.

## Control Flow
Kconfig evaluation first requires `ARCH_ZYNQMP` for the menu. If enabled, `ZYNQMP_FIRMWARE` controls whether the core firmware objects are built. The debug option is only visible/selectable when the core firmware support and debugfs are both available.

## Dependencies
- Architecture symbol `ARCH_ZYNQMP`.
- `MFD_CORE`, selected by the core firmware option.
- `DEBUG_FS` for the debug API option.

## Integration Points
- The companion Makefile uses `CONFIG_ZYNQMP_FIRMWARE` to build `zynqmp.o`, `zynqmp-ufs.o`, and `zynqmp-crypto.o`.
- The debug option controls compilation of `zynqmp-debug.o` and the reachable declarations in `zynqmp-debug.h`.
- Other drivers depend on the core firmware option for access to exported ZynqMP firmware calls.

## Risks
- Because the core option defaults to yes for `ARCH_ZYNQMP`, build failures in dependent objects affect default ZynqMP builds.
- Debug support is intentionally tied to debugfs; enabling it exposes a powerful firmware-control interface through debugfs and should remain non-default.
- Selecting `MFD_CORE` here couples firmware support to MFD infrastructure.

## Test/Build Signals
- Configuration tests should verify that `ARCH_ZYNQMP=y` makes `ZYNQMP_FIRMWARE` visible and default-enabled.
- `ZYNQMP_FIRMWARE_DEBUG` should disappear or remain disabled when `DEBUG_FS` is off.
- Build output should match the Makefile object list for each enabled symbol combination.
