# Research: sources/llvm-project/clang/test/CodeGen/asan-no-globals-no-comdat.cpp

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asan-no-globals-no-comdat.cpp`
Purpose: ensures Linux ASan ctor comdat placement depends on globals-GC mode even when the TU has no instrumented globals. Important symbol is synthesized `asan.module_ctor`; config toggles `-fsanitize-address-globals-dead-stripping` and assembler mode. Integration role is sanitizer linkage/comdat policy; risk is inconsistent ctor dedup behavior across empty and non-empty modules.
