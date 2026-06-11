# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-templates-nullptr.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-templates-nullptr.cpp`
Purpose: minimal MS ABI regression for `auto` NTTP `nullptr`. `AutoParmTemplate<nullptr>` and `AutoFunc<nullptr>()` compare old vs new compatibility spellings. Integration role: isolates the null-pointer path from the broader `auto` NTTP tests. Risk is mostly version-skew in one special constant form.
