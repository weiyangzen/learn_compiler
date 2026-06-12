# Research: sources/linux/arch/arm64/include/asm/lse.h

## Purpose
Provides the arm64 runtime-dispatch wrapper between LL/SC atomics and Large System Extensions atomics, plus an inline-patching macro for assembly sequences.

## Important APIs/Data Structures
Key interfaces are `__LSE_PREAMBLE`, `__lse_ll_sc_body(op, ...)`, and `ARM64_LSE_ATOMIC_INSN(llsc, lse)`.

## Control Flow
Callers can either use the C-expression helper `__lse_ll_sc_body()` to choose an implementation based on `ARM64_HAS_LSE_ATOMICS`, or embed both instruction streams in assembly with `ARM64_LSE_ATOMIC_INSN()`, letting the alternatives framework patch in the LSE sequence at runtime.

## Dependencies
Depends on LL/SC and LSE atomic backends, alternatives support, CPU capability detection, and compiler-type helpers.

## Integration Points
Used by arm64 atomic, percpu, and lockless code that wants one source form but optimal instructions on CPUs with or without LSE.

## Risks
Atomic operation selection must preserve semantics exactly across both backends. Any mismatch between LL/SC and LSE variants can introduce rare concurrency bugs that only appear on one CPU class.

## Test/Build Signals
Signals are successful atomic-heavy builds, correct alternatives patching on LSE-capable hardware, and concurrency tests passing on both LSE and non-LSE systems.
