# Research: sources/linux/include/dt-bindings/interrupt-controller/aspeed-scu-ic.h

## Purpose
This header defines interrupt source IDs for the Aspeed SCU interrupt controller bindings.

## Important APIs/Data Structures
It exports `ASPEED_SCU_IC_VGA_CURSOR_CHANGE`, `ASPEED_SCU_IC_VGA_SCRATCH_REG_CHANGE`, `ASPEED_AST2500_SCU_IC_PCIE_RESET_LO_TO_HI`, `ASPEED_AST2500_SCU_IC_PCIE_RESET_HI_TO_LO`, `ASPEED_AST2500_SCU_IC_LPC_RESET_LO_TO_HI`, `ASPEED_AST2500_SCU_IC_LPC_RESET_HI_TO_LO`, `ASPEED_AST2500_SCU_IC_ISSUE_MSI`, `ASPEED_AST2600_SCU_IC0_PCIE_PERST_LO_TO_HI`, `ASPEED_AST2700_SCU_IC2_LPC_RESET_LO_TO_HI`, `ASPEED_AST2700_SCU_IC2_LPC_RESET_HI_TO_LO`, `ASPEED_AST2700_SCU_IC3_LPC_RESET_LO_TO_HI`, `ASPEED_AST2700_SCU_IC3_LPC_RESET_HI_TO_LO`, among 23 exported constants/macros covering VGA change events, AST2500 PCIe/LPC reset transitions, AST2600 SCU interrupt-controller groups, and AST2700 reset edge events.

## Control Flow
There is no runtime code in this header. During device-tree preprocessing, symbolic interrupt specifier cells expand to the numeric constants in this file; at boot, the matching irqchip driver and generic IRQ domain parse those cells into Linux IRQ mappings and trigger configuration.

## Dependencies
It has no include dependencies and contributes only source-number constants; trigger flags are supplied by the parent interrupt binding as needed.

## Integration Points
Aspeed BMC DTS files use these IDs when wiring SCU status/change events into an interrupt controller node.

## Risks
The constants are SoC-generation-specific. Using an AST2500 source on an AST2600/AST2700 controller, or selecting the wrong IC group, can make reset/change events invisible.

## Test/Build Signals
Build signals are successful dtc preprocessing and `make dtbs_check` for DTS files that include this header. Runtime signals are irqchip probe success, expected `/proc/interrupts` entries, and device interrupts firing with the configured polarity or edge mode.
