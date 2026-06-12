# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_eml_cfg_regs.h

## Purpose
This file is the MMIO address map for the `TPC0_EML_CFG` debug and instrumentation block. It turns the abstract EML control families into concrete offsets in the `0x3040000` region so driver or tooling code can reach the embedded-core debug controls for TPC0.

## Important APIs/Data Structures
The map starts with `mmTPC0_EML_CFG_DBG_CNT` and `DBG_STS`, then lays out large contiguous families for `DBG_PADD_*`, `DBG_VPADD_*`, `DBG_SPADD_*`, `DBG_AGUADD_*`, `DBG_AXIHBWADD_*`, `DBG_AXILBWADD_*`, `DBG_SPDATA_*`, `DBG_AXIHBWDATA_*`, and later trace-oriented registers such as `D0_PC`, `RTTCONFIG`, `RTTPREDICATE`, `RTTTS`, and `DBG_INST_INSERT`. The structure shows two recurring data shapes: arrays of probe endpoints and arrays of per-endpoint count/match registers.

## Control Flow
There is no executable control flow in the file, but the layout suggests how tooling walks the block. A debugger starts from the top-level debug-control registers, programs one or more contiguous probe families, optionally reads back counters or captured values, and then moves into trace or injected-instruction controls at the tail of the map. The contiguous layout is also friendly to scripted dump tools that iterate over grouped offsets.

## Dependencies
The header relies on `tpc0_eml_cfg_masks.h` for field encodings and on external MMIO access helpers for actual reads and writes. It is also dependent on generated register-database accuracy because there is no handwritten validation logic here.

## Integration Points
The addresses are meaningful wherever HabanaLabs needs direct visibility into a TPC core’s internal execution state. That includes low-level debug utilities, crash triage, engineering diagnostics, and any maintenance path that needs to reset or inspect the core beyond the normal queue-manager interface.

## Risks
The block is large and repetitive, so the main integration hazard is targeting the wrong probe or count register. Another risk is assuming these addresses are safe in ordinary runtime flows; many of them look intended for invasive debug and can alter execution or observability state if touched casually.

## Test/Build Signals
The file is compile-time data only. Its strongest internal signal is the orderly grouping and monotonic address progression across probe arrays, culminating in the expected tail registers for trace configuration and debug instruction insertion rather than abruptly ending mid-family.
