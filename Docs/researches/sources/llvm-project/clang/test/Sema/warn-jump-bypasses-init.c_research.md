# Research: sources/llvm-project/clang/test/Sema/warn-jump-bypasses-init.c

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-jump-bypasses-init.c`
- Purpose: verifies C/C++ diagnostics when `goto`, `switch`, or indirect goto bypasses variable initialization, including C++ hard errors vs C compatibility warnings.
- Important symbols/config: separate verify prefixes `c`, `cxx`, `both`, `good`; functions `goto_func_1/2`, `switch_func`, `f`, and `indirect`.
- Dependencies/integration: depends on flow-sensitive jump analysis and language-mode differences; also covers GNU statement expressions and labels-as-values.
- Risks/study notes: comments document a deliberate oddity: statement expressions currently allow undiagnosed jumps past initialization even in C++; indirect goto coverage checks both bypass notes and possible target notes.
