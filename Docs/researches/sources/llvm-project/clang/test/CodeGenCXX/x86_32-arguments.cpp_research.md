# Research: sources/llvm-project/clang/test/CodeGenCXX/x86_32-arguments.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/x86_32-arguments.cpp`
Purpose: verify 32-bit x86 C++ ABI lowering for returns/arguments of nontrivial objects, multiple inheritance thunks with `byval`, member pointers, and “single-element struct” classification edge cases. Important symbols are `S`, `C`, `CallSite`, `BasicAliasAnalysis`, and the `s0_*`-`s9_*` families. Dependencies are i386 ABI classification, MI thunk emission, and member data/function pointer representation. Study note: this is a dense ABI classifier test; many cases are about whether values stay scalar/register-like or require hidden sret/byval lowering.
