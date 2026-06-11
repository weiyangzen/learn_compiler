# Research: sources/llvm-project/clang/test/Driver/aix-link-options-on-non-aix.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-link-options-on-non-aix.c`
Purpose: ensures AIX-only link options `-b`, `-K`, and `-mxcoff-build-id=` are rejected on non-AIX targets, even in both compile and link contexts. Integration role: negative coverage preventing AIX option leakage into Linux toolchains. Risk is only diagnostic-string churn.
