# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-inline-asm-negative-test.c

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-inline-asm-negative-test.c`
Purpose: negative inline-asm test for assembler rejection of an invalid SVE operand/instruction combination.

Important symbols/configuration: with `+sve +neon`, `funcB2` returns `__SVFloat32_t` and uses `"=w"` output on `fmov %[ret], wzr`, which is not valid for the generated operand kind. The `RUN` line expects failure and `FileCheck` looks for `error: invalid operand for instruction`.

Dependencies/integration role: depends on Clang preserving enough asm information for the assembler/backend to diagnose bad operand formation. It complements the positive datatype matrix with a concrete invalid case.

Risks: this only checks one invalid pattern; other malformed combinations could still fail differently. The error is assembler-facing rather than a frontend semantic diagnostic.

Study notes: unlike the crash reproducer, this one is expected to fail cleanly with an instruction-operand error, which is the preferable behavior for bad inline asm.
