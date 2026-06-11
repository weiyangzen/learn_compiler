# Research: sources/llvm-project/clang/test/CodeGenCXX/mingw-w64-seh-exceptions.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mingw-w64-seh-exceptions.cpp`
Purpose: checks that emitted EH personality matches target/exception model and that cleanup code uses `invoke`/`landingpad`. Key symbols are `Cleanup`, `foo`, `bar`, and `test()`. Dependencies/integration: x64 GNU Windows with SEH should use `__gxx_personality_seh0`; i686 GNU Windows uses DWARF personality `__gxx_personality_v0`. Risks/study notes: this is the codegen counterpart to the driver test above.
