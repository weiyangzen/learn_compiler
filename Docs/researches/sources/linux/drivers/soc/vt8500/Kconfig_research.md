# Research: sources/linux/drivers/soc/vt8500/Kconfig

## Purpose
Defines the VIA/WonderMedia SoC information driver option for VT8500-family systems.

## Important APIs/Data Structures
The main symbol is `CONFIG_WMT_SOCINFO`, a boolean option under the `ARCH_VT8500 || COMPILE_TEST` conditional menu. It selects `SOC_BUS`.

## Control Flow
When `ARCH_VT8500` is enabled, `WMT_SOCINFO` defaults to enabled. Selecting it causes the local Makefile to compile `wmt-socinfo.o`.

## Dependencies
Depends on `ARCH_VT8500 || COMPILE_TEST` and selects `SOC_BUS`.

## Integration Points
Controls inclusion of `wmt-socinfo.c`, which registers the VIA/WonderMedia chip ID with the SoC bus.

## Risks
The option is unavailable outside the architecture or compile-test guard. Since it is boolean, the driver is built in rather than modular when selected.

## Test/Build Signals
Build with `CONFIG_WMT_SOCINFO=y` and confirm kbuild includes `wmt-socinfo.o` and SoC bus support.
