# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-local-class-names.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-local-class-names.cpp`
Purpose: tests local class constructor naming when the same class name `SSSS` appears in multiple nested scopes. `FUNC`, `GORF`, `OmittingCode`, and `LocalAnonStruct` check block-local numbering, omitted dead-code scopes, and anonymous local structs with member functions. Integration role: protects local-name disambiguation for constructor symbols and local unnamed types. Risk: small changes in scope numbering can silently rename emitted constructors.
