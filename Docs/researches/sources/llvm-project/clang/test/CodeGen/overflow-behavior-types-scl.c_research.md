# Research: sources/llvm-project/clang/test/CodeGen/overflow-behavior-types-scl.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/overflow-behavior-types-scl.c`
Purpose: tests interaction between overflow-behavior types and sanitizer ignorelists (`.scl`), ensuring trapping types override broad ignorelist suppression.  
Important symbols/configuration: split-file creates four ignorelists and `test.c`; functions `foo`, `bar`, and `obt_priority_over_scl_for_sign_change_sanitizer`.  
Dependencies/integration: frontend ignorelist matching by type, sanitizer instrumentation insertion, and priority resolution between explicit type semantics and ignorelist exclusions.  
Risks/study notes: key takeaway is precedence: ignorelists suppress generic instrumentation, but `__ob_trap` still forces checks where intended.
