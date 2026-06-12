# Research: sources/linux/arch/loongarch/Kconfig.debug

## Purpose
This file defines LoongArch-specific debug and unwinder configuration choices. It narrows the set of stack unwinding implementations available on the architecture.

## Important APIs/Data Structures
The important symbols are `config UNWINDER_GUESS`, `config UNWINDER_PROLOGUE`, and `config UNWINDER_ORC`. These options select different unwinding strategies with distinct compile-time and runtime tradeoffs.

## Control Flow
Kconfig choice logic determines which unwinder implementation becomes active. That selection later affects how the architecture build and debugging/runtime diagnostics behave.

## Dependencies
It depends on the generic kernel debugging configuration framework and on the LoongArch architecture enabling the relevant unwinder backends. Downstream stacktrace and exception reporting code rely on the selected option being coherent.

## Integration Points
This file complements the main `Kconfig` by specializing the debug stack-unwinding policy for LoongArch. It influences how traps, oops reporting, and debugging tools unwind call stacks on this architecture.

## Risks
An unwinder option that does not match compiler output or frame conventions can yield misleading stack traces during debugging. Since unwinder correctness is often only exercised during failure scenarios, configuration drift can go unnoticed for a long time.

## Test/Build Signals
Build coverage comes from enabling each unwinder option in representative configs. Runtime signals include usable call stacks in oops reports, lockdep warnings, and profiling or tracing output.
