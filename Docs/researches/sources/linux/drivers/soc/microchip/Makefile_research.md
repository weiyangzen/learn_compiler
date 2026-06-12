# Research: sources/linux/drivers/soc/microchip/Makefile

## Purpose
This Makefile maps Microchip SoC Kconfig symbols to driver objects in the PolarFire SoC support directory.

## Important APIs/Data Structures
The build variables are `obj-$(CONFIG_POLARFIRE_SOC_IRQ_MUX)`, `obj-$(CONFIG_POLARFIRE_SOC_SYS_CTRL)`, and `obj-$(CONFIG_POLARFIRE_SOC_SYSCONS)`. The syscon symbol expands to two objects: `mpfs-control-scb.o` and `mpfs-mss-top-sysreg.o`.

## Control Flow
Kbuild includes each object when its matching config symbol is enabled. If `POLARFIRE_SOC_SYS_CTRL=m`, `mpfs-sys-controller.o` is built as a module; bool symbols are linked into the built-in image.

## Dependencies
All dependency decisions come from the sibling Kconfig. This file assumes those symbols have already selected required infrastructure such as regmap, MFD core, mailbox, and MTD.

## Integration Points
The build links the IRQ mux, system-controller provider, and syscon child-device providers into the kernel or module set. These objects are the implementation endpoints for the Kconfig options and OF compatibles in the listed Microchip C files.

## Risks
Because both syscon wrappers are tied to one config symbol, a build cannot enable only one of them. A mismatch between Kconfig help/module names and object names can confuse downstream packaging, though Kbuild itself is straightforward.

## Test/Build Signals
Run a Microchip defconfig or targeted `make M=drivers/soc/microchip` build with each symbol enabled. Expected outputs are `mpfs-irqmux.o`, `mpfs-sys-controller.o`, `mpfs-control-scb.o`, and `mpfs-mss-top-sysreg.o` according to the selected options.
