# Research: sources/llvm-project/clang/test/AST/ast-dump-recovery.c

Source group: `group-005028-71404d51c3e4`
Grouped report: `Docs/researches/groups/group-005028-71404d51c3e4_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-recovery.c`
- Purpose: regression coverage for `-frecovery-ast` in C mode, ensuring invalid constructs still produce dumpable `RecoveryExpr` nodes instead of crashing.
- Important symbols/config: malformed calls/operators/casts in `unmatch_arg_call`, `postfix_inc`, `unary_address`, `test1..test4`, `test7`, `test8`; `RUN` uses `not %clang_cc1 ... -frecovery-ast -fno-recovery-ast-type -ast-dump`.
- Dependencies: Clang recovery-AST machinery, diagnostic emission, AST dumper support for `contains-errors`.
- Integration role: exercises recovery wrapping in variable initializers, static locals, assignments, compound assignments, logical/comma/conditional operators, casts, builtin misuse, invalid enum constants, and bad array/function uses.
- Risks: intentionally invalid code means name mismatches and parse errors are part of the test surface; the visible `test8_GH50320_b` vs `test_8GH50320_b` mismatch is especially brittle and easy to misread during maintenance.
- Study notes: this file emphasizes structural survival, not recovered type quality; many checks only require the erroneous subtree to remain traversable under `RecoveryExpr`.
