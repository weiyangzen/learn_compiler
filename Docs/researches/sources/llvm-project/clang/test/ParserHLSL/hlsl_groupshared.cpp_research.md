# Research: sources/llvm-project/clang/test/ParserHLSL/hlsl_groupshared.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/ParserHLSL/hlsl_groupshared.cpp`
- Purpose: negative parser tests for HLSL-specific `groupshared` when not parsed as valid HLSL storage-class syntax here.
- Key details: `extern groupshared float f`, `extern float groupshared f2`, attribute-adjacent use, and `float groupshared const f4` all expect declaration-specifier errors.
- Integration/risk/study notes: ensures `groupshared` is not accidentally treated as a normal C++ type or storage-class in unsupported contexts.
