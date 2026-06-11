# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-inline-asm-crash.c

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-inline-asm-crash.c`
Purpose: regression test for a backend crash when invalid inline-asm constraints are used with SVE predicate/count types.

Important symbols/configuration: compiled with `+sve +neon` and expected to fail (`not %clang_cc1`). Two `funcB1` overload-like definitions use `"w"` constraints on `__SVBool_t` and `__SVCount_t` with `mov ... .b`. The check expects a backend fatal `Cannot select`.

Dependencies/integration role: depends on Clang inline-asm operand typing and LLVM instruction selection for SVE predicate/count types. It is explicitly a crash reproducer, not a correctness test.

Risks: the file currently codifies a backend failure path rather than a graceful diagnostic; comments note it should eventually be updated once proper patterns or assembler errors exist. Also, the duplicate function name is deliberate test input but unusual.

Study notes: the core bug is constraint/type mismatch: `"w"` is a vector register class, but `__SVBool_t` is predicate-shaped (`nxv16i1`), so the compiler attempts an invalid extension path.
