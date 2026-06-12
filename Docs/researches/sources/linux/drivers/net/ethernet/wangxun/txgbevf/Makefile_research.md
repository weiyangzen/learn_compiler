# Research: sources/linux/drivers/net/ethernet/wangxun/txgbevf/Makefile

## Purpose
This Makefile builds the WangXun TXGBE virtual-function driver object.

## Important APIs/Data Structures
- `obj-$(CONFIG_TXGBE) += txgbevf.o` ties the VF object to the TXGBE Kconfig symbol.
- `txgbevf-objs := txgbevf_main.o` states that the module currently consists only of `txgbevf_main.o`.

## Control Flow
The kernel build system uses the `CONFIG_TXGBE` value to include or omit `txgbevf.o`, then links the listed object file into the module/built-in object.

## Dependencies
- Kernel kbuild object-list syntax.
- The TXGBE Kconfig symbol from the WangXun driver area.
- Source dependency on `txgbevf_main.c`.

## Integration Points
- Integrates the VF driver into the WangXun Ethernet build.
- The VF shares the same config gate as the PF, so enabling TXGBE builds both PF-side and VF-side code in this layout.

## Risks
- There is no separate `CONFIG_TXGBEVF`; users cannot independently select the VF object from this Makefile.
- Adding more VF source files requires updating `txgbevf-objs`.

## Test/Build Signals
- `CONFIG_TXGBE=y` or `m` should cause `txgbevf_main.o` to compile and link into `txgbevf.o`.
- Build failure here would usually indicate a missing source object, typo in the object list, or unavailable TXGBE config symbol.
