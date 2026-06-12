# Research: sources/gcc/libgo/runtime/go-callers.c

## Purpose
This file implements stack walking for libgo, producing either rich `Location` records or raw PCs for runtime callers APIs.

## Important APIs/Data Structures
Key pieces are `struct callers_data`, the global recursion guard `__go_runtime_in_callers`, the skip helper `runtime_skipInCallback`, and the exported routines `runtime_callers`, `Callers`, `runtime_callersRaw`, `runtime_pcInlineCallers`, and `alreadyInCallers`.

## Control Flow
The main callback filters out split-stack helpers, thunk/recover frames, signal trampolines, and selected runtime frames to keep output aligned with gc behavior. `runtime_callers` walks the current stack with `backtrace_full`, post-fills missing names from `backtrace_syminfo`, and returns the collected depth. `Callers` adapts that to the public Go slice API, while `runtime_callersRaw` and `runtime_pcInlineCallers` provide specialized raw-PC and inline-stack variants.

## Dependencies
It depends on libbacktrace plus runtime atomics, allocation, string conversion, and the backtrace-state helper in `go-caller.c`. The recursion guard exists specifically because some glibc versions can deadlock in `dl_iterate_phdr` if sampling interrupts a backtrace.

## Integration Points
This is central runtime plumbing for `runtime.Callers`, panic/reporting paths, profilers, and any code that needs Go-like stack traces from gccgo-generated binaries.

## Risks
Frame skipping is heuristic and deliberately tuned to mimic the gc toolchain, so it can drift as runtime internals evolve. The code is also fragile around signal delivery, incomplete unwind info, and mixed Go/C stacks, which are exactly the conditions stack walkers struggle with.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
