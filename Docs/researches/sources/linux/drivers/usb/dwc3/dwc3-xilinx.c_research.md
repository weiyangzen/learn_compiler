# Research: sources/linux/drivers/usb/dwc3/dwc3-xilinx.c

## Purpose
`dwc3-xilinx.c` is the Xilinx ZynqMP and Versal DWC3 glue driver. It enables wrapper clocks, performs platform-specific reset/PHY sequencing, programs coherent DMA traffic routing, adds a software-node request-info override when needed, populates the child DWC3 core, and implements PM clock/PHY handling.

## Important APIs/data structures
`struct dwc3_xlnx` stores clock bulk data, device, wrapper registers, a platform init callback, and optional USB3 PHY. `dwc3_xlnx_init_zynqmp()` handles ZynqMP resets, optional USB3 PHY, PIPE clock/power-present programming, ULPI reset GPIO, and coherency routing. `dwc3_xlnx_init_versal()` masks/unmasks PHY reset, cycles a reset control, and programs USB2 coherency routing. `dwc3_set_swnode()` adds `snps,gsbuscfg0-reqinfo` for coherent child nodes.

## Control flow
Probe maps wrapper registers, selects the OF match init callback, gets/enables all clocks, runs the platform init, optionally creates the managed software node, populates OF children, enables runtime PM, and takes a runtime PM reference. Remove/shutdown depopulate children, disable clocks, and mark runtime PM suspended. Runtime PM disables/enables clocks. System suspend exits the optional USB3 PHY and disables clocks; resume enables clocks and reinitializes/powers the PHY.

## Dependencies
Depends on clock bulk APIs, reset controls, optional generic PHY, GPIO descriptors, OF address/DMA coherency helpers, IOMMU detection, OF platform population, and runtime PM.

## Integration points
Compatible strings are `xlnx,zynqmp-dwc3` and `xlnx,versal-dwc3`. The wrapper uses child `snps,dwc3` DMA coherency to decide whether to add a core property, and it programs Xilinx traffic-routing registers so USB DMA reaches DDR through the coherent/FPD path.

## Risks
ZynqMP reset assertion is skipped when the USB3 PHY is absent to avoid breaking USB3 setups with incomplete DT, which can mask DT mistakes. PHY init/power-on error paths call `phy_exit()` on optional handles and depend on PHY API tolerance for NULL. Coherency routing must match SMMU/CCI expectations; wrong DT coherency can break DMA. `of_match_node()` is assumed to return a match for probed devices.

## Test/build signals
Build requires Xilinx firmware headers, PHY, reset, clock, GPIO, OF, and PM support. Runtime signals include successful platform init for both compatibles, child DWC3 probe, coherent DMA with SMMU/IOMMU, ULPI reset GPIO behavior, USB3 PHY power-on, and clock/PHY restoration after suspend/resume.
