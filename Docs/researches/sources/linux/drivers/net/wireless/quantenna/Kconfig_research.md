# Research: sources/linux/drivers/net/wireless/quantenna/Kconfig

## Purpose
This Kconfig file introduces the Quantenna wireless vendor menu and gates the nested qtnfmac driver options.

## Important APIs/Data Structures
The symbol `WLAN_VENDOR_QUANTENNA` is a boolean vendor selector defaulting to `y`. When enabled, it sources `drivers/net/wireless/quantenna/qtnfmac/Kconfig`.

## Control Flow
Kconfig presents the vendor prompt and includes qtnfmac options only if selected. The vendor symbol itself does not directly build code.

## Dependencies
There are no direct dependencies here. PCI, CFG80211, firmware loader, and CRC dependencies are declared in the nested qtnfmac Kconfig.

## Integration Points
The file is part of the broader wireless vendor configuration tree and pairs with `quantenna/Makefile`, which descends into qtnfmac based on `CONFIG_QTNFMAC`.

## Risks
Disabling the vendor selector hides the PCIe driver prompt even though existing configs may expect Quantenna support to be visible by default. Tooling should not confuse the vendor selector with the actual qtnfmac build symbol.

## Test/Build Signals
Menuconfig should show "Quantenna wireless cards support"; with it enabled, qtnfmac PCIe support should become configurable. No object should be built from this symbol alone.
