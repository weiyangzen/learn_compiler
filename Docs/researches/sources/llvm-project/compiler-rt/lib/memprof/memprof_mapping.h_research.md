# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_mapping.h

## Purpose
Defines MemProf's application-memory to shadow-memory mapping and inline access-recording helpers. It describes both normal 64-byte aggregation counters and optional 8-byte histogram counters.

## Important APIs/Data Structures
Important constants and macros include `SHADOW_SCALE`, `SHADOW_OFFSET`, `SHADOW_GRANULARITY`, `MEMPROF_ALIGNMENT`, `MEM_GRANULARITY`, `MEM_TO_SHADOW`, `HISTOGRAM_GRANULARITY`, `HISTOGRAM_MAX_COUNTER`, `HISTOGRAM_MEM_TO_SHADOW`, `SHADOW_ENTRY_SIZE`, low/high memory and shadow bounds, and shadow-gap bounds. Important inline APIs include `MemToShadowSize`, address classification helpers, `MemToShadow`, `AddrIsAlignedByGranularity`, `RecordAccess`, and `RecordAccessHistogram`.

## Control Flow
Runtime control flow uses these formulas to classify addresses, map user allocation ranges to shadow ranges, increment counters on instrumented loads/stores, clear counters on allocation, and reserve/protect shadow memory during initialization.

## Dependencies
Depends on `memprof_internal.h`, global `__memprof_shadow_memory_dynamic_address`, and `kHighMemEnd` initialized during runtime startup. It also reads flags for shadow-gap behavior.

## Integration Points
Integrates compiler instrumentation callbacks in `memprof_rtl.cpp`, allocator shadow clearing/counting in `memprof_allocator.cpp`, and shadow mapping setup in `memprof_shadow_setup.cpp`.

## Risks
Risks include off-by-one mapping errors, invalid assumptions when shadow scale changes, counter overflow in non-histogram mode, saturated histogram counters, and address-space layout incompatibilities. Many callers depend on `SHADOW_ENTRY_SIZE == 8`.

## Test/Build Signals
Build signals are compile-time constants and runtime checks in `PrintAddressSpaceLayout` and access functions. Tests should verify mapping boundaries, shadow gap protection, histogram saturation, and access counts for aligned allocation ranges.

