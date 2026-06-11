# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2b-deducing-this-cc.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2b-deducing-this-cc.cpp`
Purpose: checks calling-convention selection for explicit object parameter member functions on i386 MSVC. Important symbols are `CC::T::g/h/i`, static `f`, and callers `a/b/c/d`; checks confirm `__cdecl`, `__thiscall`, and default conventions map to the expected manglings/call convs. Risk: ABI-sensitive and specific to explicit-object-parameter lowering.
