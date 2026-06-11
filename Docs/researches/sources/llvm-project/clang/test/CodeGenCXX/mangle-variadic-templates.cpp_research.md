# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-variadic-templates.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-variadic-templates.cpp`
Purpose: compact Itanium suite for pack mangling. `f0`-`f10` cover template argument packs, function parameter packs, pack expansions in tuple-like types, function types, non-type packs, template-template packs, and arrays sized by `sizeof...`; one case is marked FIXME. Integration role: good focused reference for `J...E`, `Dp...`, and pack-expansion syntax in manglings. Risk: array/pack interaction still has at least one known incorrect encoding.
