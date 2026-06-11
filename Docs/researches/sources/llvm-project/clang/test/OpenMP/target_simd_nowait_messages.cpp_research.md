# Research: sources/llvm-project/clang/test/OpenMP/target_simd_nowait_messages.cpp

Source group: `group-005941-128ad54c7481`
Grouped report: `Docs/researches/groups/group-005941-128ad54c7481_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_nowait_messages.cpp`
Purpose: version-gated parsing test for `nowait`, especially the OpenMP 6.0 change from “extra tokens ignored” to real parse errors for parenthesized forms. The file is minimal by design, combining `nowait` with `device` and malformed expressions to isolate grammar behavior; integration role is regression coverage for clause parsing across language-version switches, and the main risk is future grammar updates invalidating the expected 5.x vs 6.0 split.
