# Research: sources/linux/arch/x86/lib/retpoline.S

## Purpose
Houses the x86 mitigation thunks for indirect branches and returns: classic retpolines, lfence/jump alternatives, call-depth tracking thunks, ITS thunks, and return/untraining thunks for SRSO and Retbleed-style mitigations.

## Important APIs/Data Structures
Key exported symbols include the per-register `__x86_indirect_thunk_*` family, optional `__x86_indirect_call_thunk_*` and `__x86_indirect_jump_thunk_*`, `entry_untrain_ret`, `its_return_thunk`, `srso_alias_untrain_ret`, and `__x86_return_thunk`. Important macros are `POLINE`, `THUNK`, `CALL_THUNK`, `JUMP_THUNK`, and the `ALTERNATIVE`/`ALTERNATIVE_2` patch sites keyed by CPU features.

## Control Flow
Indirect-thunk generation is macro-driven across all registers using `GEN-for-each-reg.h`. At runtime, alternatives patch each thunk into the best sequence for the current CPU: full retpoline, lfence+jump, or direct jump when mitigation is unnecessary. Return-side code similarly selects between plain safe return, warning thunk, or specialized untraining sequences depending on `CONFIG_MITIGATION_*` and CPU feature bits.

## Dependencies
Depends on x86 alternative patching, unwind hints, speculation-mitigation macros, per-CPU call-depth state, and build-time configuration flags from headers such as `<asm/nospec-branch.h>` and `<asm/alternative.h>`.

## Integration Points
The file is a central integration point for compiler-generated thunk calls, objtool return rewriting, and runtime alternatives. Comments explicitly note that `__x86_return_thunk` is "magical" for compiler options like `-mfunction-return=thunk-extern`.

## Risks
This code is correctness- and microarchitecture-critical. Alignment, exact opcode bytes, same-section jump behavior, and cacheline placement are part of the mitigation contract; small textual changes can invalidate security assumptions or objtool recognition.

## Test/Build Signals
No tests live in the file, but there are strong build-time signals: exported thunk symbols, extensive `CONFIG_MITIGATION_*` conditionals, and dependence on alternatives/objtool patching. Failures typically surface as objtool warnings, missing thunk symbols, or boot-time mitigation breakage.
