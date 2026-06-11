# Research: sources/llvm-project/clang/test/SemaCXX/friend2.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/friend2.cpp`
Purpose: focuses on redefinition rules for friend functions defined inside classes and class templates, including when instantiation triggers the conflict. Symbols/config: grouped cases `func1`-`func_37`, `pr22307`, `pr17923`, `pr8035`, `pr14785`, `D30375`, `PR39742`. Dependencies/integration: exercises ODR-like behavior for injected friend definitions, delayed until template instantiation where appropriate. Risks/study: key distinction is declaration checking versus emitted definition conflicts; many templates are harmless until instantiated.
