# Research: sources/llvm-project/clang/test/CIR/CodeGen/Inputs/std-compare.h

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/Inputs/std-compare.h`
Purpose: local libc++-style support header modeling C++20 comparison category types for CIR tests. Symbols/config: `partial_ordering`, `weak_ordering`, `strong_ordering`, helper enums `_EqResult/_OrdResult/_NCmpResult`, unspecified comparison parameter type, inline constexpr named instances, friend operators, conversions. Deps/integration: pure header-only semantic scaffolding for CIR/C++ codegen tests. Risks/study notes: compact but ABI-relevant; stores category state in signed-char payloads and implements the full comparison operator surface.
