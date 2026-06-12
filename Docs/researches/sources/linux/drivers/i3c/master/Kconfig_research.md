# Research: sources/linux/drivers/i3c/master/Kconfig

## Purpose
This Kconfig file declares selectable I3C master-controller drivers and their platform/build dependencies.

## Important APIs/Data Structures
- `ADI_I3C_MASTER`, `CDNS_I3C_MASTER`, `DW_I3C_MASTER`, `AST2600_I3C_MASTER`, `SVC_I3C_MASTER`, `MIPI_I3C_HCI`, `MIPI_I3C_HCI_PCI`, and `RENESAS_I3C` are controller choices.
- Most MMIO controllers depend on `HAS_IOMEM`.
- Cadence, DesignWare, and Silvaco exclude `ALPHA || PARISC` because they need string I/O helpers.
- `AST2600_I3C_MASTER` depends on `DW_I3C_MASTER` and selects `MFD_SYSCON`.
- `MIPI_I3C_HCI_PCI` depends on HCI and PCI and selects `MFD_CORE`.

## Control Flow
There is no runtime control flow. Configuration choices determine which controller objects or subdirectories are included by `drivers/i3c/master/Makefile`.

## Dependencies
- Top-level `drivers/i3c/Kconfig` includes this file only when `I3C` is enabled.
- Architecture and bus dependencies constrain which drivers can be built.

## Integration Points
- Each enabled symbol maps directly to an object or subdirectory in the master Makefile.
- Module help text documents expected module names for several controllers.

## Risks
- Misspelled or overly broad dependencies can expose drivers on unsupported architectures.
- AST2600 is not standalone; it layers platform support on top of the DesignWare driver.
- HCI PCI support requires both the HCI core and PCI.

## Test/Build Signals
- Build each option as `y` and `m` where dependencies permit.
- Run `COMPILE_TEST` configurations for platform-specific drivers such as AST2600 and Renesas.
- Confirm AST2600 selects syscon support and HCI PCI selects MFD core.
