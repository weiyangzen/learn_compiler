# Research: sources/linux/arch/sh/kernel/perf_callchain.c

## Purpose
Exports SH kernel callchains to perf by unwinding from a pt_regs snapshot.

## Important APIs/Data Structures
- Key functions: `callchain_address()`, `perf_callchain_kernel()`

## Control Flow
perf_callchain_kernel() stores the starting PC, then invokes the active unwinder through unwind_stack(). callchain_address() filters each unwound address before perf_callchain_store() appends it.

## Dependencies
- Included headers indicate dependencies on `linux/kernel.h`, `linux/sched.h`, `linux/perf_event.h`, `linux/percpu.h`, `asm/unwinder.h`, `asm/ptrace.h`.

## Integration Points
Bridges perf_event callchain collection to the generic SH unwinder abstraction rather than implementing its own frame walk.

## Risks
Perf sampling often occurs in interrupt or PMU contexts. If unwinding is wrong or too fragile there, callchains become misleading or sampling can destabilize the system.

## Test/Build Signals
- Build signal is successful linkage with perf and unwinder helpers. Runtime signal is plausible kernel callchain capture in perf samples on SH.
