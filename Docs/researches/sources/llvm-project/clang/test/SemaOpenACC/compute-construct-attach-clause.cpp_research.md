# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-attach-clause.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-attach-clause.cpp`
Purpose: C++ version of `attach` validation with templates and ignored user-defined pointer convertibility. Important symbols/config: `S` with `operator int*()`, template `Templ<T,TPtr,TStruct,R1>`, NTTP reference `R1`, and instantiation via `CEVar`. Dependencies/integration: confirms `attach` accepts actual pointer variables/members only, rejects scalars/arrays/composites even if a conversion operator exists, and diagnoses template cases at instantiation. Risks/study notes: concise but clear evidence that OpenACC attach semantics are based on operand identity/type, not implicit conversion paths.
