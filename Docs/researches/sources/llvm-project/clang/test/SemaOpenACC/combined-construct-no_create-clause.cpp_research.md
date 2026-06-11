# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-no_create-clause.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-no_create-clause.cpp`
Purpose: C++ version of `no_create` clause validation with templates and NTTP edge cases. Important symbols/config: `Complete`, `TemplUses`, `NTTP`, reference/non-reference NTTP distinctions, dependent array section lengths, and instantiation notes. Dependencies/integration: ensures C++ references, dependent expressions, and template parameters are classified correctly as valid OpenACC variable references or rejected. Risks/study notes: mirrors `present` closely; good for studying where templated data-clause behavior is intentionally shared.
