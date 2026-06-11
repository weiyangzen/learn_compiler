# Research: sources/llvm-project/clang/test/CodeGen/sanitize-ignorelist-mainfile.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-ignorelist-mainfile.c`
Purpose: tests `mainfile:` ignorelist matching for sanitizers, using `split-file` to create temporary sources and lists. Important visible pieces are generated `a.list`-`d.list`, header `a.h`, main file `a.c`, inline `load`, and `foo`; checks compare ASan/UBSan instrumentation presence versus absence depending on mainfile rules and per-sanitizer sections. Dependencies are cc1, address+alignment sanitizers, and special-case-list parsing; integration role is ignorelist resolution against the compilation’s main source file, not only function/type/source path rules. Risk/study notes: mainfile matching affects all code in the TU, including inline header code, so mistakes have wide impact.
