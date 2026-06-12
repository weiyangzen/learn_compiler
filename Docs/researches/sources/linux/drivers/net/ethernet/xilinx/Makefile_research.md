# Research: sources/linux/drivers/net/ethernet/xilinx/Makefile

## Purpose
This Makefile maps Xilinx Ethernet Kconfig symbols to their kbuild objects.

## Important APIs/Data Structures
- `ll_temac-objs := ll_temac_main.o ll_temac_mdio.o`.
- `obj-$(CONFIG_XILINX_LL_TEMAC) += ll_temac.o`.
- `obj-$(CONFIG_XILINX_EMACLITE) += xilinx_emaclite.o`.
- `xilinx_emac-objs := xilinx_axienet_main.o xilinx_axienet_mdio.o`.
- `obj-$(CONFIG_XILINX_AXI_EMAC) += xilinx_emac.o`.

## Control Flow
Kbuild links composite objects for LL TEMAC and AXI Ethernet from their component source files when the related Kconfig symbols are enabled.

## Dependencies
- Symbols from `xilinx/Kconfig`.
- Source files in the same directory, including files outside this work item for EMACLITE and AXI main/MDIO support.

## Integration Points
- Combines LL TEMAC core and MDIO helper into one driver object.
- Combines AXI Ethernet main and MDIO helper into the `xilinx_emac` object.

## Risks
- The comment says "Xilink" rather than "Xilinx", which is cosmetic.
- Adding/removing source files for composite drivers requires updating these object lists.

## Test/Build Signals
- `CONFIG_XILINX_LL_TEMAC` should compile both `ll_temac_main.o` and `ll_temac_mdio.o`.
- `CONFIG_XILINX_AXI_EMAC` should compile `xilinx_axienet_main.o` and `xilinx_axienet_mdio.o`.
