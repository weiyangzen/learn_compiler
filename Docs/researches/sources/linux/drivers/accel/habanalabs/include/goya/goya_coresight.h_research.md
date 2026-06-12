# Research: sources/linux/drivers/accel/habanalabs/include/goya/goya_coresight.h

## Purpose
Defines enumeration indexes for Goya CoreSight-related debug blocks. The header is a naming and indexing contract for trace, funnel, bus-monitor, and performance-monitor resources rather than executable logic.

## Important APIs/Data Structures
- `enum goya_debug_stm_regs_index` names STM trace sources such as CPU, DMA, MMU, PCIe, PSOC, and TPC units.
- `enum goya_debug_etf_regs_index` names ETF trace sinks/buffers for similar hardware blocks.
- `enum goya_debug_funnel_regs_index` names funnel instances used to merge trace streams.
- `enum goya_debug_bmon_regs_index` names bus-monitor channels for CPU, DMA, MME, MMU, PCIe, and TPC traffic.
- `enum goya_debug_spmu_regs_index` names SPMU blocks attached to major engines.

## Control Flow
There is no runtime control flow in this file. Consumers use the enums as stable table indexes when building register maps, debugfs views, or trace collection code for Goya debug hardware.

## Dependencies
- No includes beyond the header guard.
- Depends on surrounding driver code to associate each enum value with concrete MMIO register addresses or descriptor arrays.

## Integration Points
- Likely consumed by Goya debug and profiling code that allocates per-block arrays or iterates over debug components.
- The `FIRST` and `LAST` sentinels support range loops and bounds checking in debug infrastructure.

## Risks
- Enum order is ABI-like for internal tables; inserting or reordering entries can silently break existing index-based mappings.
- The header carries only names, so mismatches between these enums and actual register tables would be hard to detect at compile time.

## Test/Build Signals
- Build signal is limited to successful compilation of users that index arrays with these enums.
- Runtime confidence comes from debug/trace features enumerating all expected blocks without off-by-one failures.
