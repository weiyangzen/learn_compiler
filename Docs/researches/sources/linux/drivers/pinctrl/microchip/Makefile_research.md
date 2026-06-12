# Research: sources/linux/drivers/pinctrl/microchip/Makefile

## Purpose

This Makefile maps Microchip pinctrl Kconfig symbols to the object files built by kbuild.

## Important APIs/Data Structures

- `obj-$(CONFIG_PINCTRL_PIC64GX) += pinctrl-pic64gx-gpio2.o` builds the PIC64GX GPIO2 pinctrl driver.
- `obj-$(CONFIG_PINCTRL_POLARFIRE_SOC) += pinctrl-mpfs-iomux0.o` builds the PolarFire IOMUX0 pinctrl driver.
- `obj-$(CONFIG_PINCTRL_POLARFIRE_SOC) += pinctrl-mpfs-mssio.o` builds the PolarFire MSSIO pinctrl driver.

## Control Flow

- Kbuild expands `obj-y` entries when the corresponding bool symbol is enabled.
- A single PolarFire Kconfig symbol causes both PolarFire objects to be compiled into the kernel image.
- PIC64GX is controlled independently by its own symbol.

## Dependencies

- Symbol definitions live in the adjacent `Kconfig`.
- The object names correspond to C source files in the same directory.
- kbuild supplies the `obj-$(CONFIG_*)` mechanism.

## Integration Points

- Architecture and defconfig selections feed this Makefile through resolved `CONFIG_PINCTRL_*` values.
- Platform drivers inside the compiled objects perform OF matching at runtime.
- The Makefile is the build-system bridge between Microchip pinctrl configuration and source compilation.

## Risks

- Adding a new Microchip driver requires both a Kconfig entry and a Makefile object entry; this file has no fallback discovery.
- `PINCTRL_POLARFIRE_SOC` cannot build only IOMUX0 or only MSSIO through this Makefile.
- Object names must remain synchronized with source filenames.

## Test/Build Signals

- Build signal: `CONFIG_PINCTRL_PIC64GX=y` should include `drivers/pinctrl/microchip/pinctrl-pic64gx-gpio2.o`.
- Build signal: `CONFIG_PINCTRL_POLARFIRE_SOC=y` should include both PolarFire object files.
- Failure signal: undefined references to driver symbols or missing object errors indicate mismatch between this file and source/Kconfig names.
