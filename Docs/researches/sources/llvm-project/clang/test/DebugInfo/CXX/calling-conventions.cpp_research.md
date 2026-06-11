# Research: sources/llvm-project/clang/test/DebugInfo/CXX/calling-conventions.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/calling-conventions.cpp`
Purpose: verifies calling-convention encodings in debug subroutine types on Windows/MSVC targets. Key symbols are `A::thiscallcc`, `cdeclcc`, `fastcallcc`, `stdcallcc`, `vectorcallcc`; integration is mapping frontend calling conventions to DWARF/CodeView `cc` values and object-pointer flags. Risk: ABI metadata mismatches here affect debugger interpretation.
