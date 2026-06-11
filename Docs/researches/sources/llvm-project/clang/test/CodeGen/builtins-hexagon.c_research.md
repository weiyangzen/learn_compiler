# Research: sources/llvm-project/clang/test/CodeGen/builtins-hexagon.c

Source group: `group-005756-ae7952c4e143`
Grouped report: `Docs/researches/groups/group-005756-ae7952c4e143_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-hexagon.c`
Purpose: Large smoke test covering a broad slice of Hexagon builtin-to-intrinsic lowering on `hexagonv65` with HVX 128B enabled.

Important symbols/configuration: `REQUIRES: hexagon-registered-target`; `RUN` uses `-target-cpu hexagonv65 -target-feature +hvxv65 -target-feature +hvx-length128b`. A single `test()` function invokes hundreds of builtins from scalar units (`A2`, `A4`, `C2`, `C4`, `F2`, `M2`, `M4`, `M5`, `M6`, `S2`, `S4`, `S5`, `S6`, `Y2`, `Y4`, `Y5`) plus bit-reversed and circular memory builtins. Local `v64`, `v128`, `v256` variables provide HVX-typed operands.

Dependencies: The full Hexagon builtin table in Clang and the corresponding LLVM Hexagon intrinsic namespace. This file is effectively a coverage net for target builtin registration.

Integration role: Broad regression guard for builtin name resolution, overload selection, and CodeGen plumbing. If builtin definitions, TableGen output, or intrinsic mappings drift, this file should fail quickly.

Risks: It mostly checks symbol presence, not precise signatures or operand ordering. Because nearly every call uses literal zeros, it gives weak coverage for immediate validation, pointer semantics, return-value structure, and optimization-sensitive lowering. The file is also large enough that maintenance noise can hide meaningful regressions.

Study notes: The most informative clusters are the special memory builtins near the end: bit-reversed (`__builtin_brev_*`), circular (`__builtin_circ_*`), and `__builtin_HEXAGON_prefetch`. The file is best read as an inventory test rather than a behavioral one.
