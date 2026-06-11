# Research: sources/llvm-project/clang/test/Modules/cxx17-exception-spec.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx17-exception-spec.cpp`
Purpose: regression for C++17 `noexcept` evaluation when imported declarations and pending function bodies are deserialized together. Key symbols: `return_true`, `X::f`, alias `T`. Role: avoids failed exception-spec evaluation during load. Risk: subtle sequencing bug reproducer.
