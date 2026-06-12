# Research: sources/linux/drivers/net/ethernet/synopsys/Kconfig

## Purpose
This Kconfig file defines configuration gates for Synopsys Ethernet drivers, specifically the DWC XLGMAC core and its PCI bus glue.

## Important APIs/Data Structures
The important symbols are `NET_VENDOR_SYNOPSYS`, `DWC_XLGMAC`, and `DWC_XLGMAC_PCI`. `DWC_XLGMAC` is tristate and depends on `HAS_IOMEM` and `HAS_DMA`; it selects `BITREVERSE` and `CRC32`. `DWC_XLGMAC_PCI` depends on both `DWC_XLGMAC` and `PCI`.

## Control Flow
Kconfig controls build-time visibility. Enabling vendor support reveals the XLGMAC option; enabling XLGMAC reveals PCI support. These settings determine which object files are compiled through the local Makefile.

## Dependencies
The driver needs MMIO and DMA support. VLAN/hash filtering code uses CRC32 and bit-reversal helpers, hence the selected library symbols. PCI glue requires PCI core support.

## Integration Points
The Makefile consumes `CONFIG_DWC_XLGMAC` and `CONFIG_DWC_XLGMAC_PCI`. Kernel menu configuration consumes this file to expose driver choices.

## Risks
Only PCI bus support is represented in this subset; platform/OF support would need additional symbols. `NET_VENDOR_SYNOPSYS` defaulting to `y` exposes downstream driver prompts by default.

## Test/Build Signals
Useful signals are `make menuconfig` visibility, `CONFIG_DWC_XLGMAC=m/y` compiling the core object, and `CONFIG_DWC_XLGMAC_PCI=m/y` adding PCI probe support.
