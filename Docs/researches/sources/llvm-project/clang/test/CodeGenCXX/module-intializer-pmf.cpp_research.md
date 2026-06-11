# Research: sources/llvm-project/clang/test/CodeGenCXX/module-intializer-pmf.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/module-intializer-pmf.cpp`
Purpose: verifies one module initializer covers globals from global module fragment, exported interface, and private module fragment. Key symbols are globals `G`, `IM`, `P` and the synthesized `_ZGIW6HasPMF`. Dependencies/integration: module initializer aggregation, not PMF semantics despite filename typo/legacy naming. Risks/study notes: three separate `__cxx_global_var_init` calls are intentionally funneled through one module-init function.
