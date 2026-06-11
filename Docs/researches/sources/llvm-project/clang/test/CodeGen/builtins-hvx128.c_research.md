# Research: sources/llvm-project/clang/test/CodeGen/builtins-hvx128.c

Source group: `group-005756-ae7952c4e143`
Grouped report: `Docs/researches/groups/group-005756-ae7952c4e143_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-hvx128.c`
Purpose: Massive Hexagon HVX 128-byte CodeGen smoke test for the `V6` 128B builtin surface.

Important symbols/configuration: `REQUIRES: hexagon-registered-target`; `RUN` uses `-target-cpu hexagonv65 -target-feature +hvxv65 -target-feature +hvx-length128b`. Local `q128`, `v128`, `v256` vectors stand in for predicate, 128B vector, and 256B vector values. The file covers masked stores, predicate ops, arithmetic, shifts, compares, pack/unpack, multiply families, gather/scatter, lookup-table ops, muxes, and many accumulator forms.

Dependencies: HVX 128B builtin declarations, LLVM Hexagon `.128B` intrinsics, and the predicate materialization helper `__builtin_HEXAGON_V6_vandvrt_128B(...)`. The leading comment calls out “special and ugly” builtins that take a vector in place of an HVX predicate.

Integration role: This is the comprehensive width-specific regression suite for HVX 128B builtin lowering. It validates that Clang picks the 128B intrinsic family across a very wide overload set and that predicate-typed interfaces are accepted.

Risks: Like `builtins-hexagon.c`, it is mostly symbol-presence coverage. Many checks do not lock down full signatures, so some ABI-shape regressions could slip through if the intrinsic name remains the same. Predicate handling is a known complexity point because several interfaces accept vectors and predicates in nonuniform ways.

Study notes: The file is valuable for understanding HVX naming conventions: `.dv` usually indicates double-vector inputs, `.acc` accumulator forms, `.q` / `.nq` predicate-controlled variants, and `.128B` width-specific overloads. The repeated use of `__builtin_HEXAGON_V6_vandvrt_128B(q128, -1)` shows how tests synthesize a predicate value from a raw vector.
