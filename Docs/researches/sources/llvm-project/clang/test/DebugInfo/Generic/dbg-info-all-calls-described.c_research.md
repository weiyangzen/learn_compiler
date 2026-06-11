# Research: sources/llvm-project/clang/test/DebugInfo/Generic/dbg-info-all-calls-described.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/dbg-info-all-calls-described.c`
Purpose: matrix test for when `DIFlagAllCallsDescribed` should appear based on DWARF version, tuning, optimization, and `-gno-call-site-info`. Important symbols are declarations/definitions `declaration1..4` and `force_irgen`, plus the `HAS-ATTR/NO-ATTR/LINE-TABLES-ONLY` modes. Integration role is call-site info feature gating in `DISubprogram`; risk is feature-policy changes across debugger tunings.
