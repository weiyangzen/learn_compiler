# Research: sources/linux/arch/mips/pic32/Kconfig

## Purpose
This Kconfig file defines the top-level configuration menu for the MIPS PIC32 port, including machine selection and built-in device-tree choices. It is the build-time gate that determines whether the PIC32-specific code and DTB selections are compiled.

## Important APIs/data structures
- `config PIC32MZDA`: machine option for the Microchip PIC32MZDA platform.
- `config DTB_PIC32_MZDA_SK`: built-in DTB selector for the starter kit.
- Multiple `select` statements that pull in architecture capabilities such as `USE_OF`, `COMMON_CLK`, `SYS_HAS_EARLY_PRINTK`, and `PINCTRL`.

## Control flow
There is no runtime control flow. During configuration, if `MACH_PIC32` is enabled, the user chooses a machine type and optionally a built-in DTB. Selecting `PIC32MZDA` causes the kernel to include the corresponding subdirectory and prerequisite subsystems needed by the port.

## Dependencies
- Tied to the enclosing `MACH_PIC32` symbol.
- Pulls in core MIPS, OF, clock, pinctrl, and gpiolib options through `select`.

## Integration points
- Directly controls whether `arch/mips/pic32/common/` and `arch/mips/pic32/pic32mzda/` objects are built.
- The DTB choice affects what `get_fdt()`/`__dtb_start` can provide during early PIC32 boot.

## Risks
- Heavy use of `select` forces subsystem enablement and can hide missing dependency modeling.
- Only one concrete board DTB is offered here, so unsupported boards depend on external DTB provisioning.

## Test/build signals
- `.config` should show `CONFIG_PIC32MZDA=y` and optionally `CONFIG_DTB_PIC32_MZDA_SK=y` for this port.
- Build inclusion of the PIC32 directories and built-in DTB is the primary signal that this Kconfig path was selected.
