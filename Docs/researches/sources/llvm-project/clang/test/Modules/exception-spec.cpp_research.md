# Research: sources/llvm-project/clang/test/Modules/exception-spec.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/exception-spec.cpp`
Purpose: regression for noexcept-ness of destructors involving friend declarations and multiple inheritance after module import. Key symbols: `PR38627::X/Y/A/B`. Role: exception-spec merging and implicit destructor semantics regression. Risk: compile-only with `static_assert(noexcept(...))`.
