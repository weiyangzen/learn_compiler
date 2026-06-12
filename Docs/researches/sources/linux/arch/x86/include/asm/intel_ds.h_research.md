# Research: sources/linux/arch/x86/include/asm/intel_ds.h

## Purpose
Defines the Intel Debug Store memory layout and associated buffer sizing constants for BTS and PEBS tracing.

## Important APIs/Data Structures
- Key data structures: structs `debug_store`, `debug_store_buffers`.
- Important macros/constants: `_ASM_INTEL_DS_H`, `BTS_BUFFER_SIZE`, `PEBS_BUFFER_SHIFT`, `PEBS_BUFFER_SIZE`, `ARCH_PEBS_THRESH_MULTI`, `ARCH_PEBS_THRESH_SINGLE`, `MAX_PEBS_EVENTS_FMT4`, `MAX_PEBS_EVENTS`, `MAX_PEBS_EVENTS_MASK`, `MAX_FIXED_PEBS_EVENTS`

## Control Flow
Perf/debug code allocates or references the per-CPU `cpu_debug_store`, populates the buffer-base/index/threshold fields, and relies on the constants here to dimension backing storage correctly.

## Dependencies
- Direct includes: `<linux/percpu-defs.h>`.
- Build signal from the file itself: approximately 47 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by x86 perf and debug-store setup to allocate per-CPU DS areas, size BTS/PEBS buffers, and program hardware thresholds.

## Risks
This structure mirrors hardware expectations. Layout or threshold mistakes corrupt PEBS/BTS capture or cause PMI behavior to fail under load.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
