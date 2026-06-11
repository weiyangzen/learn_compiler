# Research: sources/llvm-project/clang/test/Driver/aix-err-options.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-err-options.c`
Purpose: checks that `-G` is rejected uniformly for 32- and 64-bit AIX XCOFF targets in preprocessing, LLVM emission, compile, assembly, and link-like invocations. Integration role: negative test for unsupported-option diagnostics. Study note: this is a compact example of using `not %clang` plus multiple phases to ensure consistent front-door rejection.
