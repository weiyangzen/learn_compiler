# Research: sources/llvm-project/clang/test/CodeGen/builtins-hvx64.c

Source group: `group-005757-3579f673420f`
Grouped report: `Docs/researches/groups/group-005757-3579f673420f_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-hvx64.c`
Purpose: exhaustive CodeGen coverage for Hexagon HVX v65 builtins when targeting 64-byte vectors. The single `test()` function calls a very large cross-section of `__builtin_HEXAGON_V6_*` entry points and uses `FileCheck` comments to ensure Clang lowers each builtin to the expected `@llvm.hexagon.V6.*` intrinsic.

Important symbols/configuration: the test is gated by `hexagon-registered-target` and compiled with `-triple hexagon-unknown-elf -target-cpu hexagonv65 -target-feature +hvxv65 -target-feature +hvx-length64b`. Local vector variables model HVX operand classes: `q64` and `v64` are 64-byte vectors, `v128` is a 128-byte double vector. The opening masked-store cases document a special ABI wrinkle: some builtins take an HVX vector operand where the semantic concept is a predicate.

Dependencies/integration role: this sits at the Clang builtin-to-LLVM-intrinsic boundary for Hexagon. It depends on target-specific builtin definitions, type checking for HVX vector widths, and Hexagon intrinsic naming conventions staying stable.

Risks: coverage is broad but shallow. Most checks only assert that the intrinsic symbol name appears, not that every operand, return type, or immediate encoding is correct. Because the file is monolithic and repetitive, it is easy for missing coverage or copy/paste mistakes to hide in the noise.

Study notes: useful as a lookup table for builtin naming patterns: predicate ops (`pred.*`), predicated vector ops (`*q`, `*nq`), double-vector forms (`*.dv`), accumulator forms (`*.acc`), and saturating variants (`*.sat`). The `q64` uses via `__builtin_HEXAGON_V6_vandvrt(q64, -1)` also show how predicate-like values are synthesized in tests.
