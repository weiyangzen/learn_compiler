# Research: sources/llvm-project/bolt/test/runtime/X86/shrinkwrapping-lock.s

## Purpose
This test ensures BOLT shrink-wrapping does not insert a restore between an X86 `lock` prefix and the instruction it modifies.

## Important APIs/data structures
The function `main` saves `%rbx`, conditionally uses it in a cold block, and includes `lock add %r12,0x0(%rsp)` near the domination frontier where a restore might be moved. `mystring` is used to create observable work.

## Control flow
`main` branches around a cold block based on argc. The cold path updates `mystring`, calls `puts`, executes the locked add, then joins the epilogue.

## Dependencies
It depends on `llvm-mc`, `link_fdata`, `llvm-strip`, `%clang`, `llvm-bolt`, and Linux runtime support.

## Integration points
The fixture targets BOLT frame optimization and MC-level treatment of `lock` as a separate prefix instruction.

## Risks
Inserting loads or restores between `lock` and `add` would change instruction semantics and can create invalid machine code behavior.

## Test/build signals
BOLT must report one spill moved by load/store and the optimized program must run with argument `1`.
