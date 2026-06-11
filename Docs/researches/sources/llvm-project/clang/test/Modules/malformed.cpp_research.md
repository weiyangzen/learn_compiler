# Research: sources/llvm-project/clang/test/Modules/malformed.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/malformed.cpp`
Purpose/role: tests diagnostics and path rendering when malformed headers are encountered during module builds. Important symbols/configuration: relative `-I Inputs/malformed`, macro-driven `#include STR(HEADER)`, and three scenarios: unmatched braces in module `malformed_a`, illegal import placement in `malformed_b`, and instantiation diagnostics in imported module `c`. Dependencies/integration: `%S/Inputs/malformed` provides the malformed headers and module maps. Risks/study notes: path normalization in module diagnostics is explicitly under test here.
