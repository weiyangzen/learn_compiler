# Research: sources/linux/drivers/i3c/master/Makefile

## Purpose
This Makefile maps I3C master-controller Kconfig symbols to controller driver objects and the MIPI HCI subdirectory.

## Important APIs/Data Structures
- `obj-$(CONFIG_ADI_I3C_MASTER) += adi-i3c-master.o`
- `obj-$(CONFIG_CDNS_I3C_MASTER) += i3c-master-cdns.o`
- `obj-$(CONFIG_DW_I3C_MASTER) += dw-i3c-master.o`
- `obj-$(CONFIG_AST2600_I3C_MASTER) += ast2600-i3c-master.o`
- Additional entries include Silvaco, MIPI HCI, and Renesas controller paths.

## Control Flow
There is no runtime flow. The kernel build system includes the listed object files or descends into `mipi-i3c-hci/` according to enabled configuration symbols.

## Dependencies
- Controlled by `drivers/i3c/master/Kconfig`.
- All objects depend on the top-level I3C core being enabled because this subdirectory is included only under `CONFIG_I3C`.

## Integration Points
- Connects controller implementation files to the I3C core build.
- The HCI directory has its own Makefile for composing the HCI core and PCI glue.

## Risks
- A Kconfig symbol/object mismatch prevents the selected controller from building.
- AST2600 depends on DesignWare symbols but is compiled as its own platform wrapper.

## Test/Build Signals
- Enable each master Kconfig symbol and confirm the expected object is compiled.
- Build with `CONFIG_MIPI_I3C_HCI` to verify subdirectory traversal.
