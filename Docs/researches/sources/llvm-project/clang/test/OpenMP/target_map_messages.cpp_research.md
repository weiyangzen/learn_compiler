# Research: sources/llvm-project/clang/test/OpenMP/target_map_messages.cpp

Source group: `group-005928-4bd7404ffa1b`
Grouped report: `Docs/researches/groups/group-005928-4bd7404ffa1b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_messages.cpp`
Purpose: large semantic diagnostics suite for `map` clauses across OpenMP versions, extension modes, C/C++, and `-fopenmp` vs `-fopenmp-simd`.

- Configuration: many `RUN:` lines vary `-fopenmp-version` (`40`, `45`, `50`, `51`, `52`, `60`), extension mode (`-fopenmp-extensions` on/off), language mode (`C` via `CCODE` and C++), and verification prefixes (`lt50`, `ge51`, `ompx`, etc.).
- Important symbols: template `SA<T,I>::func`, `SAclient`, `tmain`, `main`, support structs/classes like `SB`, `SC`, `SD`, `S1`-`S9`, `Array1D`, `dim`.
- Core behavior: checks parsing, lvalue/addressability rules, contiguous-array-section validation, pointer-vs-section conflicts, duplicate mappings, threadprivate rejection, incomplete/non-trivially-copyable-type diagnostics, unsupported map types (`release`, `delete` on `target`), and version-gated modifiers such as `present`, `iterator`, `self`, `ompx_hold`.
- Integration role: this is a front-end/Sema contract test rather than codegen; it encodes the user-visible diagnostic matrix that downstream OpenMP tooling and tests depend on.
- Dependencies: OpenMP version gating in Clang Sema, extension feature switches, template instantiation diagnostics, array-section shape analysis, member/pointer mapping rules.
- Risks: extremely brittle to wording changes in diagnostics and to spec-version policy changes; also easy to introduce accidental prefix mismatches because the same source line is verified under many mode combinations.
- Study notes: this file is effectively the semantic rules catalog for `map`; the prefix scheme tells you which behaviors are standardized, which are extensions, and which changed between OpenMP 5.0, 5.1, 5.2, and 6.0.
