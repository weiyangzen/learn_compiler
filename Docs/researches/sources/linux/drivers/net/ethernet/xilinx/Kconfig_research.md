# Research: sources/linux/drivers/net/ethernet/xilinx/Kconfig

## Purpose
This Kconfig file defines the Xilinx Ethernet vendor menu and selectable drivers for Ethernet Lite, AXI Ethernet, and LL TEMAC cores.

## Important APIs/Data Structures
- Vendor gate: `NET_VENDOR_XILINX`.
- Driver symbols: `XILINX_EMACLITE`, `XILINX_AXI_EMAC`, and `XILINX_LL_TEMAC`.
- Selected libraries: `PHYLIB` for EMACLITE and LL TEMAC, `PHYLINK` and `DIMLIB` for AXI Ethernet.

## Control Flow
When `NET_VENDOR_XILINX` is enabled, users can select individual Xilinx Ethernet drivers. Each symbol enforces required memory-mapped I/O and supporting network PHY/DMA libraries.

## Dependencies
- `HAS_IOMEM` for all listed drivers.
- `XILINX_DMA` for AXI Ethernet.
- `PHYLIB`, `PHYLINK`, and `DIMLIB` selected according to driver needs.

## Integration Points
- Feeds `xilinx/Makefile` object selection.
- Controls whether `ll_temac_main.c`/`ll_temac_mdio.c` and AXI Ethernet files are built.

## Risks
- AXI Ethernet cannot build without `XILINX_DMA`; platform configs must enable that dependency.
- LL TEMAC uses PHYLIB rather than phylink, so Kconfig expresses a different integration model than AXI Ethernet.

## Test/Build Signals
- Enabling each symbol should compile its corresponding objects from the Xilinx Makefile.
- Config testing should cover each driver as built-in and module when dependencies permit.
