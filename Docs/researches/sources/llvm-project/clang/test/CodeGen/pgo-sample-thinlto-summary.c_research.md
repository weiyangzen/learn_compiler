# Research: sources/llvm-project/clang/test/CodeGen/pgo-sample-thinlto-summary.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pgo-sample-thinlto-summary.c`
Purpose: checks that sample-PGO-specific transforms like indirect call promotion and loop unrolling run during normal compilation but are skipped under ThinLTO compile-only mode, and that this affects inlining. Important symbols are `foo`, `bar`, `baz`, and global `g`; dependencies are `-fdebug-pass-manager`, sample profiles, and `-flto=thin`. Integration role: protects ThinLTO summary-generation pipeline boundaries; risk is pass-pipeline evolution changing exactly where optimizations are deferred.
