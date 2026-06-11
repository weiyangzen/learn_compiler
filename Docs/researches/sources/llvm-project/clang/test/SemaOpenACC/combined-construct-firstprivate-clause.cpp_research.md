# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-firstprivate-clause.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-firstprivate-clause.cpp`
Purpose: C++ version of `firstprivate` validation with templates, references, enums, NTTPs, and dependent sub-array lengths. Important symbols/config: `Complete`, `TemplUses`, `NTTP`, `#TEMPL_USES_INST`, `#NTTP_INST`, and cases such as `Pointer[:I]` vs invalid non-reference NTTP usage. Dependencies/integration: checks template-time and instantiation-time validation of OpenACC variable references, including that non-reference NTTP values are not treated as variables. Risks/study notes: dense template coverage; especially helpful for studying how dependent array-section lengths are accepted while dependent variable operands may still be rejected later.
