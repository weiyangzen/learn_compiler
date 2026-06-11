# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-deviceptr-clause.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-deviceptr-clause.cpp`
Purpose: C++ extension of `deviceptr` semantic checks with templates and user-defined conversions present but not accepted implicitly. Important symbols/config: `S` has `operator int*()`, `Templ<T,TPtr,TStruct,R1>`, NTTP reference `R1`, and instantiation via `CEVar`. Dependencies/integration: verifies OpenACC clause checking is based on the referenced variable’s actual type/category, not on convertibility; also covers template-instantiation diagnostics. Risks/study notes: good evidence that OpenACC variable clauses do not treat conversion operators as satisfying pointer requirements.
