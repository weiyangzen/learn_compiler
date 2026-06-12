# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/Kconfig

## Purpose
This Kconfig file defines the Quantenna FullMAC core symbol and the user-visible PCIe driver option for QSR1000/QSR2000/QSR10g chipsets.

## Important APIs/Data Structures
`QTNFMAC` is a tristate core symbol selected by `QTNFMAC_PCIE` and defaults to the PCIe setting. `QTNFMAC_PCIE` is a user-visible tristate depending on `PCI` and `CFG80211`, selecting `QTNFMAC`, `FW_LOADER`, and `CRC32`.

## Control Flow
Selecting PCIe support builds both the common qtnfmac module/object and the PCIe transport module/object. The help text notes that modular builds produce `qtnfmac.ko` and `qtnfmac_pcie.ko`.

## Dependencies
Dependencies match the assigned Makefile and code structure: cfg80211 is needed by `cfg80211.c`, firmware loading by the PCIe transport, CRC32 by transport/protocol logic, and PCI by the PCIe bus implementation.

## Integration Points
The symbols are consumed by `qtnfmac/Makefile` and by the parent Quantenna Makefile. `QTNFMAC` gates common objects including `core.o`, `commands.o`, `trans.o`, `cfg80211.o`, `event.o`, `util.o`, and `qlink_util.o`.

## Risks
Because `QTNFMAC` has no prompt, it must remain correctly selected by transport options. A new non-PCIe transport would need to select the same core. Changing defaults can alter whether common and PCIe modules are built together.

## Test/Build Signals
Configuration with `QTNFMAC_PCIE=m` should build both `qtnfmac.ko` and `qtnfmac_pcie.ko`. Built-in selection should compile both common and PCIe object sets into the kernel.
