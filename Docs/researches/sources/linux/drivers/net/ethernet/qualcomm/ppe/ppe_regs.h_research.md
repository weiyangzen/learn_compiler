# Research: sources/linux/drivers/net/ethernet/qualcomm/ppe/ppe_regs.h

## Purpose
This header defines the IPQ PPE hardware register and table addresses, entry counts, strides, bit fields, and helper macros used by the PPE configuration and debugfs code.

## Important APIs/Data Structures
- Address/count/increment macros cover BM scheduler and counters, parser counters, service-code tables, VLAN/port/VSI/L2 tables, RSS hash registers, scheduler L0/L1 tables, ring queue maps, queue admission-control tables, and unicast/multicast drop counters.
- Field masks use `GENMASK()` and `BIT()`.
- Setter macros such as `PPE_SERVICE_SET_BYPASS_BITMAP`, `PPE_VSI_SET_*`, `PPE_MRU_MTU_CTRL_SET_*`, `PPE_BM_PORT_FC_SET_*`, and queue group setters use `FIELD_MODIFY()` to update table-word arrays.
- `PPE_CPU_PORT_MULTICAST_FORCE_DROP_CNT_TBL_ADDR()` computes per-multicast-queue counter addresses.

## Control Flow
The header has no executable control flow. Its macros are expanded by `ppe_config.c` and `ppe_debugfs.c` when building register values, selecting table entries, and decoding counters.

## Dependencies
It includes Linux bitfield support and relies on standard bit macro definitions. Consumers must use regmap or another MMIO mechanism to access the addresses.

## Integration Points
`ppe_config.c` uses this header to program hardware tables after reset. `ppe_debugfs.c` uses the same definitions to read and clear counters. `ppe.c` regmap access ranges must include the addresses declared here.

## Risks
This file is the single source of raw hardware layout; incorrect addresses, entry counts, strides, or bit masks can corrupt PPE state or produce misleading diagnostics. The `FIELD_MODIFY()` macros operate on arrays with assumed word positions, so callers must allocate/read enough words before using them.

## Test/Build Signals
Compile-time signal is successful macro expansion in PPE config/debugfs. Runtime validation comes from successful `ppe_hw_config()`, sane debugfs counter reads, and regmap not rejecting declared register accesses.
