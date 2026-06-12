# Research: sources/linux/arch/mips/include/asm/sn/sn0/hubpi.h

## Purpose
This header defines the IP27 hub Processor Interface (PI) register map: protection, CPU presence/enable control, interrupt pending/masking, cross-calls, realtime/profiler timers, BIST controls, graphics counters, and hub error-reporting registers.

## Important APIs/Data Structures
The file exports a large constant set for PI register offsets and field masks, including interrupt pending/mask registers, cross-call registers, realtime compare and profiling controls, BIST registers, graphics control, and a broad error-reporting block centered on `PI_ERR_INT_PEND`, `PI_ERR_STATUS0_[AB]`, and `PI_ERR_STATUS1_[AB]`. Important typed views include `pi_err_stack`, `pi_err_stat0`, and `pi_err_stat1`, plus `rtc_time_t`. Higher-level composite masks such as `PI_FATAL_ERR_CPU_A`, `PI_MISC_ERR_CPU_A`, and `PI_ERR_GENERIC` summarize error classes for consumers.

## Control Flow
Although the header has no standalone functions, it defines the control surface for several critical flows: enabling/disabling CPUs, routing interrupts, sending cross-calls, programming realtime/profiling interrupts, running BIST, and decoding or clearing processor-interface errors. The grouped fatal/misc error macros show how consumers are expected to classify raw pending bits before deciding on handling policy.

## Dependencies
It includes `<linux/types.h>` and expects generic hub-access infrastructure elsewhere to read or write the named offsets. Many of its constants are used by other SN headers in this subset, including `intr.h` and `gda.h`.

## Integration Points
SGI SN interrupt handling, IPI/cross-call code, timer setup, CPU presence logic, and error diagnostics all integrate through this header. `asm/sn/intr.h` directly uses PI interrupt-register offsets, and `gda.h` points `PROMOP_REG` at `PI_ERR_STACK_ADDR_A`.

## Risks
This is central control-plane hardware state, so mistakes are expensive. Mislabeling interrupt or timer offsets breaks basic CPU communication; misdecoding error status can hide severe hardware faults or trigger spurious panic paths. The file also spans both policy-neutral register names and higher-level error classification macros, increasing the blast radius of any wrong constant.

## Test/Build Signals
Build signal: successful compilation of SGI SN CPU-control, timer, interrupt, and error-handling code. Runtime signals are working cross-calls and timers, correct interrupt masks/pending behavior, and meaningful PI error reporting and classification.
