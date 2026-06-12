# Research: sources/linux/arch/x86/lib/cmpxchg8b_emu.S

## Purpose
Implements software emulation of `cmpxchg8b` for plain memory and percpu memory on 32-bit x86 when native support is unavailable or unavailable in the needed form.

## Important APIs/Data Structures
- Defines `cmpxchg8b_emu` and `this_cpu_cmpxchg8b_emu`.
- Inputs and outputs follow the native `cmpxchg8b` convention: compare old `%edx:%eax` with memory, replace using `%ecx:%ebx`, and communicate success through ZF.

## Control Flow
- Each routine disables interrupts, compares low then high halves, stores the new value on success, otherwise reloads the current memory value into `%eax:%edx`, sets or clears ZF in the saved flags word, restores flags, and returns.
- The percpu variant performs the same algorithm against `__percpu` memory operands.

## Dependencies
- Includes export/linkage support plus percpu and processor-flag headers.
- Plain-memory emulation is omitted when `CONFIG_X86_CX8` is present; percpu emulation is omitted under UML.

## Integration Points
- Exported `cmpxchg8b_emu` can be used outside this library when hardware CX8 is absent.
- Supports higher-level atomic or percpu helpers that expect compare-exchange semantics on older CPUs.

## Risks
- Not lock-prefixed and not NMI-safe; correctness depends on very constrained execution contexts.
- Manual ZF manipulation must exactly mirror native instruction behavior for callers that branch on flags.

## Test/Build Signals
- Included conditionally in 32-bit builds by `arch/x86/lib/Makefile`.
- Export visibility and correct flag/register behavior are the key runtime validation points.
