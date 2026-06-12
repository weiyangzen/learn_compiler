# Research: sources/linux/arch/parisc/include/asm/perf_event.h

## Purpose
Minimal PARISC perf-event helper for capturing caller register state.

## Important APIs/Data Structures
Important macros/constants: `perf_arch_fetch_caller_regs`.

## Control Flow
The `perf_arch_fetch_caller_regs` macro populates a `pt_regs` snapshot with PSW, instruction pointer, and stack pointer for sample attribution.

## Dependencies
Direct include dependencies: `asm/psw.h`.

## Integration Points
Used by the generic perf subsystem when taking software-side call-site samples on PARISC.

## Risks
Bad register capture degrades stack traces and event attribution rather than causing immediate boot failure, but it undermines performance diagnostics.

## Test/Build Signals
Signals are successful perf builds and coherent sampled IP/SP values in perf captures.
