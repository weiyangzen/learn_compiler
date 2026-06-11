# Research: sources/llvm-project/clang/test/AST/ast-dump-ppc-types.c

Source group: `group-005026-d5b56ff3b986`
Grouped report: `Docs/researches/groups/group-005026-d5b56ff3b986_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-ppc-types.c`
Purpose: target-dependent AST smoke test for PowerPC-only builtin vector/matrix-register typedefs.

Important symbols/config:
- Multiple `RUN` lines: PowerPC (`future`, `pwr10`, `pwr9`, `pwr8`) must expose `__dmr2048`, `__dmr1024`, `__vector_quad`, `__vector_pair`.
- Negative runs on `x86_64`, `arm`, and `riscv64` use alternate check prefixes to ensure absence.
- Checks target implicit `TypedefDecl` and `BuiltinType`.

Dependencies/integration role:
- Depends on target initialization logic in Clang for builtin types.
- ABI/tooling-relevant because these target-specific builtins affect type availability and downstream AST consumers.

Risks/study notes:
- Narrow textual test, but good at catching accidental cross-target leakage or renamed builtin spellings.
- Positive and negative target coverage makes it more than a single-target regression.
