# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/guarded_pool_allocator.cpp

## Purpose
This file implements the core GWP-ASan guarded pool allocator. It samples allocations into guarded slots, records metadata/backtraces, catches invalid and double frees internally, and coordinates recoverable crash reporting.

## Important APIs/Data Structures
Key methods include `init`, `allocate`, `deallocate`, `disable`, `enable`, `iterate`, `uninitTestOnly`, `preCrashReport`, `postCrashReportRecoverableOnly`, `getSize`, `reserveSlot`, `freeSlot`, and alignment helpers. It manipulates `AllocatorState`, `AllocationMetadata`, `FreeSlots`, `PoolMutex`, `BacktraceMutex`, and thread-local PRNG/recursive-guard state.

## Control Flow
Initialization reserves the guarded pool, maps metadata/free-slot arrays, initializes sampling rate and PRNG, and optionally installs fork handlers. Allocation rejects unsupported sizes/alignments, reserves a slot, randomly left/right aligns the user pointer, maps backing pages, records metadata, and captures allocation trace. Deallocation validates the exact pointer, raises internal faults for invalid/double free, records deallocation trace, unmaps the slot, and returns it to the free list.

## Dependencies
It depends on crash-handler APIs, options, platform-specific mapping/PRNG/page functions, mutexes, utilities, and common metadata helpers.

## Integration Points
Supporting allocators call `shouldSample()`, `allocate()`, and `deallocate()`. Optional signal handlers call pre/post crash hooks and read state/metadata. Platform-specific source files implement mapping, page-size, PRNG, and fork behavior.

## Risks
Correctness depends on page-aligned mapping, slot arithmetic, non-recursive unwinding, and lock ordering. Internally raised faults deliberately touch a protected address; signal-handler races are documented in code. Recoverable mode permanently removes crashed slots, reducing pool capacity.

## Test/Build Signals
Allocator behavior is exercised by basic, alignment, slot reuse, iterate, enable/disable, late init, recoverable, never-allocated, backtrace, and crash-handler tests.
