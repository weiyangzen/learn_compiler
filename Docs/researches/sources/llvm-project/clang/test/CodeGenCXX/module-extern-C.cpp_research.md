# Research: sources/llvm-project/clang/test/CodeGenCXX/module-extern-C.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/module-extern-C.cpp`
Purpose: ensures `extern "C"` functions defined in a C++20 module interface still emit unmangled C symbols. Key symbols are `foo`, `bar`, `baz`, and `double_func`, plus the global module fragment include. Dependencies/integration: C++20 module parsing combined with C linkage handling. Risks/study notes: small but important check that module ownership does not leak into linkage naming.
