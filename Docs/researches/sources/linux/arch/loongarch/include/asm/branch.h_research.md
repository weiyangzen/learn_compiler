# Research: sources/linux/arch/loongarch/include/asm/branch.h

## Purpose
Defines the LoongArch-side contract for exception return PC helpers. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- functions/hooks: exception_era, compute_return_era

## Control Flow
Callers read `regs->csr_era` via `exception_era()` and advance it by one fixed-width instruction via `compute_return_era()`, so exception restart logic stays centralized around the saved trap frame.

## Dependencies
- includes: <asm/ptrace.h>

## Integration Points
Integrated by the interrupt and exception entry code, where the saved register frame, local IRQ state, vector dispatch, and deferred IRQ work all need a shared architecture vocabulary.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Signals come from architecture build coverage and from runtime fault, tracing, or interrupt paths reaching the expected handlers without corrupting the saved register frame.
