# Research: sources/llvm-project/clang/test/SemaObjCXX/lit.local.cfg

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/lit.local.cfg`
Purpose: local lit configuration that prevents accidental use of `%clang` driver in `SemaObjCXX` tests. It prepends a substitution mapping `%clang\b` to a hard failure string. Dependencies: LLVM lit `config.substitutions`. Integration role: enforces test discipline so these tests run with `%clang_cc1`, keeping diagnostics stable and driver-independent. Risk/study note: if tests start relying on driver behavior, this config intentionally blocks them.
