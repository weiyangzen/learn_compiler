# Research: sources/llvm-project/clang/test/OpenMP/target_update_messages.cpp

Source group: `group-005978-dac1a9afda69`
Grouped report: `Docs/researches/groups/group-005978-dac1a9afda69_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_update_messages.cpp`
Purpose: broad syntax/sema test for the directive itself, including mandatory `to`/`from`, modifier parsing (`mapper`, `present`), unsupported clauses, C++23 subscript corner cases, declare-target visibility, and non-contiguous section rules across OpenMP versions. Important symbols are declare-target globals `y`/`z`, mapper `id`, arrays `marr`/`arr`/`dptr`/`iarr`, and version tags `lt50`/`lt51`/`ge50`/`ge51`; dependencies are parser, mapping analysis, and host/device visibility checks. Integration role: acts as the central frontend contract test for `target update` diagnostics. Risk is very high for spec-version feature work because one change can cascade across modifier parsing, array-section legality, and visibility diagnostics.
