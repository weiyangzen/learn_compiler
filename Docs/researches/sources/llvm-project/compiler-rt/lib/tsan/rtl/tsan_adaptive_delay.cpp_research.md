# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_adaptive_delay.cpp

## Purpose
Implements optional adaptive delay injection for TSan to expose races by perturbing synchronization and atomic timing under a time budget.

## Important APIs/Data Structures
Key internal structures are `DelaySpec`, `AdaptiveDelayImpl`, `TimeBudget`, and `AddressSampler`; public implementation methods back `AdaptiveDelay::Init`, sync, atomic, and thread lifecycle delay hooks.

## Control Flow
Initialization parses delay flags and seeds per-thread state. Runtime hooks sample by operation class, consult the time-budget controller, optionally apply address exponential backoff, and execute spin/yield/sleep delays while recording approximate delay cost.

## Dependencies
Depends on interception helpers, sanitizer internal allocation/common errno utilities, TSan flags, TSan interface, current thread state, and scheduler/usleep helpers.

## Integration Points
Called from TSan synchronization, atomic, and thread lifecycle paths when `enable_adaptive_delay` is set.

## Risks
Delay estimates are approximate and not a strict wall-time overhead guarantee. Address sampler is deliberately racy and can over-sample. Invalid flag strings terminate the process.

## Test/Build Signals
Build signal is compilation with current `ThreadState::adaptive_delay_state`. Runtime signals are verbose initialization logs and changed scheduling when adaptive delay flags are enabled.
