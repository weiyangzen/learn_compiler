# Research: sources/llvm-project/clang/test/Headers/import_header_unit_after_pragma.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/import_header_unit_after_pragma.cpp`
- Purpose: Header-unit regression when a normal include with `#pragma GCC visibility` precedes a header-unit import.
- Notes: The `compare` header is textual and `bz0.h` includes it before import; this guards parser/module state around pragma handling.
