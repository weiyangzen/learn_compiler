# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac5.c

## Purpose
This file implements DWMAC5-specific extensions used by DWMAC510-class stmmac operation tables: automotive safety feature configuration and reporting, safety interrupt decoding, RX parser programming, and flexible PPS output programming.

## Important APIs/Data Structures
`struct dwmac5_error_desc` describes safety error bits. Static arrays map MAC, MTL, and DMA safety error bits to short and detailed names. Public callbacks are `dwmac5_safety_feat_config()`, `dwmac5_safety_feat_irq_status()`, `dwmac5_safety_feat_dump()`, `dwmac5_rxp_config()`, and `dwmac5_flex_pps_config()`. RX parser programming uses `struct stmmac_tc_entry`; PPS uses `struct stmmac_pps_cfg`.

## Control Flow
Safety configuration enables selected ECC, parity, timeout, and data parity features depending on `asp` capability level and optional config. Safety IRQ status reads MTL/DMA safety status, dispatches to MAC/MTL/DMA handlers, logs each set bit, increments stats, and returns whether an uncorrectable error occurred. RX parser config temporarily disables RX, disables the parser, writes entries in priority order including fragments and the last/all-pass entry, sets NVE/NPE, re-enables the parser, then restores RX. Flexible PPS validates busy and timebase parameters, writes target time, interval, width, and activation command.

## Dependencies
The file depends on `common.h`, DWMAC4/DWMAC5 register definitions, stmmac core structures, PTP register definitions, Linux bitops, polling, and division helpers.

## Integration Points
`dwmac4_core.c` wires these functions into `dwmac510_ops` and some DWMAC410 callbacks. Stmmac safety, traffic-control/RX parser, PTP PPS, and FPE-related paths enter this file through operation-table callbacks.

## Risks
Safety logging assumes the stats layout matches the 32-bit module grouping used by `STAT_OFF` and dump indexing. RX parser programming disables RX and must restore the original `GMAC_CONFIG` even on failure. PPS period math divides by sub-second increment and rejects very small periods; callers must provide consistent PTP timebase flags.

## Test/Build Signals
Build signal is successful DWMAC5 helper compilation and linkage into DWMAC510 ops. Runtime signals include safety feature enablement by capability level, correct safety stats/logs under injected ECC/parity events, RX parser rule installation and packet classification, RX restoration after parser errors, and PPS output timing on capable hardware.
