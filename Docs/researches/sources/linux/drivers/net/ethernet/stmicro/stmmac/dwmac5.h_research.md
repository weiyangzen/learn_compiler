# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac5.h

## Purpose
This header defines DWMAC5 register offsets, bit fields, and function prototypes for safety features, RX parser programming, flexible PPS outputs, and related DWMAC5 queue/FPE controls.

## Important APIs/Data Structures
Definitions cover MAC FSM/DPP safety status and control, PPS control and per-output target/interval/width registers, RX parser control and indirect access registers, MTL ECC control/status/interrupt registers, MTL data parity controls, DMA safety/ECC registers, VLAN fail queue controls, and FPE interrupt enable. It declares `dwmac5_safety_feat_config()`, `dwmac5_safety_feat_irq_status()`, `dwmac5_safety_feat_dump()`, `dwmac5_rxp_config()`, and `dwmac5_flex_pps_config()`.

## Control Flow
The header has no executable flow. Its fields are used to enable safety mechanisms, clear and decode safety interrupts, access RX parser tables through indirect writes, and program PPS target and interval registers.

## Dependencies
It depends on Linux bit macros and on stmmac-defined types such as `struct stmmac_safety_feature_cfg`, `struct stmmac_safety_stats`, `struct stmmac_tc_entry`, and `struct stmmac_pps_cfg` in users.

## Integration Points
`dwmac5.c` is the primary implementation consumer. `dwmac4_core.c` exposes the declared functions through DWMAC410/DWMAC510 operation tables. The stmmac safety, traffic-control, PTP, and FPE paths depend on these definitions when DWMAC5 hardware features are detected.

## Risks
Bitfield helpers such as `PPSx_MASK`, `TRGTMODSELx`, and `PPSCMDx` index into shared PPS control fields; index mistakes can alter the wrong PPS output. Safety interrupt names and masks must match hardware ASP capability levels. RX parser indirect access fields must be used with busy polling to avoid corrupting table writes.

## Test/Build Signals
Build signals are successful compilation of `dwmac5.c` and DWMAC510 ops. Runtime signals include PPS control writes per output index, safety interrupt enable/status handling, RX parser table access without busy timeouts, VLAN fail queue programming, and FPE interrupt enable behavior on supported hardware.
