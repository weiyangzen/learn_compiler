# Research: sources/llvm-project/clang/test/DebugInfo/CXX/atexit-stub.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/atexit-stub.cpp`
Purpose: validates CodeView debug info for MSVC-style dynamic atexit destructor stubs emitted for local statics. Key symbols are template `c<B>`, function `d`, static local `f`, and the artificial subprogram name for the destructor helper. Risk: helper naming and line-0 location attachment are ABI/toolchain-specific.
