# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_nrtr_regs.h

## Purpose
This header gives concrete MMIO offsets for the `TPC0_NRTR` router/interface block. It maps the network-routing controls for TPC0 into address space, covering credit control, arbitration observability, split-transaction tuning, address-range tables, and regulator state.

## Important APIs/Data Structures
The important macros are the address families themselves: `mmTPC0_NRTR_HBW_MAX_CRED` and `LBW_MAX_CRED`; `DBG_E_ARB` through `DBG_L_ARB` plus the corresponding `*_ARB_MAX` registers; the ten-entry `SPLIT_COEF_*` table and associated `SPLIT_CFG`, saturation, token-reset, and timeout registers; eight-entry HBW range mask/base arrays split into low/high parts; sixteen-entry LBW range mask/base arrays; and tail registers for `RGLTR`, its read/write results, and the scrambling controls named in the companion mask header.

## Control Flow
The address layout implies staged programming: global credit setup near the start, then debug/arbitration observability, then a contiguous split-policy table, and finally large HBW/LBW range tables. Driver code using this file would choose the relevant offset family, combine it with fields from the mask header, and program the router before launching workloads that exercise the TPC.

## Dependencies
This file depends on `tpc0_nrtr_masks.h` for the field meanings. It also assumes the surrounding driver can distinguish `TPC0_NRTR` from the later `TPCn_RTR` blocks, because the names are similar but the hardware prototypes are not identical.

## Integration Points
These addresses connect TPC0 execution to the rest of the chip fabric. They matter to memory-path initialization, routing policy, performance tuning, and debug paths that need to inspect which address windows or arbitration lanes are active while a TPC job is running.

## Risks
The strongest risk is selecting the wrong table entry or writing the wrong instance base. The HBW and LBW range tables are repetitive and long, so off-by-one indexing errors are realistic. Another risk is assuming that reading a debug arbitration register is equivalent to reading live performance counters; the header does not document sampling behavior.

## Test/Build Signals
This is a compile-time address catalog, so build validation is shallow. The local structure is still a useful signal: register groups are monotonic, the HBW table is eight entries while the LBW table is sixteen, and the map ends in regulator and scrambling controls rather than leaving the block incomplete.
