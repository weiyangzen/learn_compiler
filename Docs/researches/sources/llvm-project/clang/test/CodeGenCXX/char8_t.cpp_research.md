# Research: sources/llvm-project/clang/test/CodeGenCXX/char8_t.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/char8_t.cpp`
- Purpose: ABI/mangling regression for `char8_t`.
- Key pieces: `f(char8_t)` and template `g` instantiated with `decltype(T() + u8"foo" + u8'r')`; RUN lines compare Itanium and MS ABI.
- Integration / risks / study notes: ensures `char8_t` participates in mangling and template type formation as a distinct fundamental type; ABI-sensitive by design.
