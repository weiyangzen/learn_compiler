# Research: sources/linux/drivers/ntb/hw/mscc/Kconfig

## Purpose
This Kconfig fragment defines the Microsemi Switchtec NTB hardware driver option. `CONFIG_NTB_SWITCHTEC` controls whether Switchtec NTB support is built.

## Important APIs/Data Structures
The file declares `config NTB_SWITCHTEC` as a tristate option named "MicroSemi Switchtec Non-Transparent Bridge Support". It selects `PCI_SW_SWITCHTEC`, ensuring the Switchtec management driver is also enabled because both drivers share the same hardware interface.

## Control Flow
When the option is enabled, Kconfig also enables the selected Switchtec PCI management support. The corresponding Makefile then builds `ntb_hw_switchtec.o`. If disabled, no Switchtec NTB object is built from this directory.

## Dependencies
The explicit dependency is a `select PCI_SW_SWITCHTEC`. The option also depends on the surrounding NTB hardware Kconfig include context. No architecture dependency is declared in this file.

## Integration Points
`sources/linux/drivers/ntb/hw/mscc/Makefile` consumes `CONFIG_NTB_SWITCHTEC`. The selected `PCI_SW_SWITCHTEC` symbol integrates this NTB support with the Switchtec management infrastructure.

## Risks
Because it uses `select`, enabling NTB Switchtec forces the management driver symbol rather than merely depending on it. That is intentional per help text, but changes in the management driver's dependencies can affect configuration validity. The implementation file is not part of this work item, so this report only covers build selection behavior.

## Test/Build Signals
Configuration signals are `CONFIG_NTB_SWITCHTEC=y`, `m`, or unset. Build signals include compilation of `ntb_hw_switchtec.o` when the symbol is enabled and inclusion of `PCI_SW_SWITCHTEC` in the resulting configuration.
