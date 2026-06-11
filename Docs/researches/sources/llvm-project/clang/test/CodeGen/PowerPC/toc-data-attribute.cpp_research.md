# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-attribute.cpp

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-attribute.cpp`
Purpose: C++ variant of TOC-data testing, including mangled names, namespace globals, static locals, and selective symbol lists.

Important symbols/configuration: `n`, static `s`, inline `test()` with static `counter`, namespace `MyNamespace::myVariable`, functions `a`, `b`, `c`. Runs compare blanket `-mtocdata` vs explicit list.

Dependencies: C++ mangling and linkage semantics under AIX/XCOFF.

Integration role: Ensures `-mtocdata` can target named C++ entities and that selection is symbol-based.

Risks: Linkage kind matters; the file explicitly distinguishes namespace globals, statics, and local statics. Selective-list behavior is easy to get wrong if matching uses source names instead of IR names.

Study notes: `counter` is `linkonce_odr` because it comes from an inline function; the test confirms TOC tagging respects that linkage.
