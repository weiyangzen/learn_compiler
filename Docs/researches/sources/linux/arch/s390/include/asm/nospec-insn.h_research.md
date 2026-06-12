# Research: sources/linux/arch/s390/include/asm/nospec-insn.h

## Purpose
Provides the assembler macro machinery that generates or invokes s390 expoline indirect-branch thunks.

## Important APIs/data structures
Important macros include `GEN_BR_THUNK`, `BR_EX`, `BASR_EX`, `__THUNK_PROLOG_NAME`, `__THUNK_EPILOG_NAME`, `__THUNK_EX_BR`, `__DECODE_R`, and `__DECODE_RR`.

## Control flow
Under `CC_USING_EXPOLINE`, the macros decode register names, emit or reference the matching `__s390_indirect_jump_rN` thunk, and record call sites in `.s390_indirect_branches` for later processing. Without expoline, the macros collapse back to direct `br`/`basr` forms.

## Dependencies
Depends on linkage/export helpers and DWARF CFI macros. Behavior changes substantially with `CONFIG_EXPOLINE_EXTERN` and `CC_USING_EXPOLINE`.

## Integration points
Used by assembly code that wants indirect branches to participate in the speculation-mitigation framework. It is the implementation companion to the policy declarations in `asm/nospec-branch.h`.

## Risks
This is mitigation-critical assembly generation. Register decode errors, wrong thunk section attributes, or incorrect fallbacks would either break builds or silently bypass the intended speculation barrier behavior.

## Test/build signals
Signals are successful assembly under the different expoline config combinations and correct presence of thunk symbols/sections in the final binary. Security testing and objdump inspection are the real confidence signals.
