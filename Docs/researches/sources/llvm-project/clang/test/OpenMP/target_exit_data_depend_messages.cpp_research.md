# Research: sources/llvm-project/clang/test/OpenMP/target_exit_data_depend_messages.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_depend_messages.cpp`
Purpose: Negative parser/sema coverage for `depend` on `target exit data`, parallel to the enter-data diagnostic file.

Important symbols/configuration: Uses template and non-template paths, invalid syntax, invalid operands, malformed array sections, incomplete types, and version-dependent expected wording for OpenMP 4.5/5.0/5.1. It also includes map-clause misuse cases such as non-lvalue `map(from : foobool(argc))`.

Dependencies/integration role: Ensures Clang enforces both `depend` rules and exit-data-specific map requirements. Template instantiation notes make sure delayed diagnostics are preserved through generic code.

Risks/study notes: This file mixes map-clause and depend-clause failures, so failures may shift if parser recovery changes. Useful for comparing operand validity rules between `map(from: ...)` and `depend(in/out/...)`.
