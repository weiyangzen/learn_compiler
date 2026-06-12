# Research: sources/linux/arch/powerpc/lib/quad.S

## Purpose
This file provides quadword load/store emulation helpers for PowerPC instruction emulation code.

## Important APIs/Data Structures
The entry points are `do_lq`, `do_stq`, `do_lqarx`, and `do_stqcx`. Inputs are effective addresses plus either register-value buffers or output CR storage depending on the operation.

## Control Flow
Each helper performs exactly one architectural quadword instruction in a fault-wrapped block. `do_lq` and `do_lqarx` load a quadword into `r6:r7` and store those halves into the caller-supplied buffer. `do_stq` stores the caller's two halves as a quadword. `do_stqcx` performs the conditional store, captures CR with `mfcr`, writes it back through the caller pointer, and returns success. All four operations use `EX_TABLE` to redirect faults to a small handler that returns `-EFAULT`; success returns `0`.

## Dependencies
It depends on PowerPC quadword opcodes/macros, standard stack/register conventions, and `-EFAULT` definitions.

## Integration Points
The makefile includes `quad.o` in `obj64-y`. The file is used by instruction-emulation code rather than by general-purpose library callers.

## Risks
Because these helpers emulate single architectural instructions, their observable behavior must match hardware closely, including CR side effects and fault return conventions.

## Test/Build Signals
There is no local selftest, but the file comments explicitly state the emulation role. Inclusion only on PPC64 is the main build-time signal.
