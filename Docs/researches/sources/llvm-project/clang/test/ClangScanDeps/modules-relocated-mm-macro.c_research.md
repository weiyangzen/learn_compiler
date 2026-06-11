# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-relocated-mm-macro.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-relocated-mm-macro.c`
Crash regression for conflicting PCM reloads after a framework is copied into an earlier `-F` search location. `tu1.m` first builds `B` against `A` from `frameworks2`; after copying `A.framework` into `frameworks1`, `tu2.m` forces `B` rebuild and then tests macro lexing with `MACRO_A`; risk area is lexer state honoring “cut off lexing” when newer PCM supersedes older one.
