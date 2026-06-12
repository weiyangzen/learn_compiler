# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/gaudi_coresight.h

## Purpose
This header enumerates Gaudi debug/trace component indices for Coresight-related infrastructure. It gives software a stable logical numbering for trace sources and sinks across STM, ETF, funnel, bus monitor, and SPMU domains.

## Important APIs/data structures
Important enums:
- `enum gaudi_debug_stm_regs_index`: indexes STM sources for MME, DMA interfaces, CPU, DMA channels, PCIe, MMU, PSOC, NIC, and TPC EML blocks.
- `enum gaudi_debug_etf_regs_index`: parallel indexing for ETF blocks, including split CPU trace channels.
- `enum gaudi_debug_funnel_regs_index`: a larger topology map covering MME, many SRAM tiles, SIF/NIF links, DMA interfaces, CPU, NIC/TPC quadrants, PCIe, PSOC, NIC blocks, and TPCs.
- `enum gaudi_debug_bmon_regs_index`: bus monitor index space for a large set of performance counters on compute, I/O, and interconnect blocks.
- `enum gaudi_debug_spmu_regs_index`: index space for SPMU units on MME, DMA channel, PCIe, MMU, NIC, and TPC blocks.

Common patterns:
- Each enum has `*_FIRST` and `*_LAST` sentinels, making range iteration straightforward.
- The names encode the chip topology directly, especially the funnel and BMON index spaces.

## Control flow
There is no runtime logic in the file. The implied control flow in consumers is:
1. Select a debug component class such as STM, ETF, funnel, BMON, or SPMU.
2. Use one of these enums as a stable index into register-offset arrays, descriptors, or routing tables.
3. Iterate from `*_FIRST` to `*_LAST` when bulk-configuring or dumping a whole debug domain.

The enums therefore drive debug configuration loops rather than device execution.

## Dependencies
Direct dependencies:
- None.

Implicit dependencies:
- Arrays or tables elsewhere that map these indices to actual MMIO base addresses or register blocks.
- Debugfs, tracing, or diagnostic code that presents these units to users.

## Integration points
- Coresight setup and trace capture.
- Performance-monitoring and bus-monitor collection.
- Debug dump infrastructure that needs a logical component inventory.

This header is pure indexing metadata; it depends on external code to bind each index to a real hardware register block.

## Risks
- The enums must stay aligned with any parallel address tables. A mismatch would silently route debug operations to the wrong unit.
- Some names are easy to confuse because they encode both unit type and topology. For example, multiple MME, NIC, and TPC entries differ only by suffix.
- No compile-time coupling to address arrays exists in this file, so index drift is a real maintenance risk.

## Test/build signals
- Build-time use is straightforward.
- Good validation would include static array-size checks in includers and runtime debug-dump smoke tests that iterate `FIRST..LAST` ranges.
- The presence of sentinel values is a positive signal that the file is intended for indexed iteration.

