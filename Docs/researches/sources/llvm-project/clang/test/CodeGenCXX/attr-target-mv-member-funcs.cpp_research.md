# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-member-funcs.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-member-funcs.cpp`
- Purpose: broad member-function MV coverage: regular methods, assignment operator, conversion operator, out-of-line definitions, and class templates.
- Important symbols/config: `S::foo`, `S::operator=`, `ConvertTo::operator S`, `S2::foo`, and `templ<T>::foo` each form MV families with default and architecture-specific variants. `bar`, `bar2`, and `templ_use` ensure uses go through ifuncs/resolvers.
- Dependencies/integration: member operators and conversion operators are integrated into the same MV machinery as ordinary methods; template instantiations generate separate resolver families per specialization.
- Risks: complex symbol naming and operator mangling make this brittle. Study note: MV applies to special member-like operators too, not just plain named functions.
