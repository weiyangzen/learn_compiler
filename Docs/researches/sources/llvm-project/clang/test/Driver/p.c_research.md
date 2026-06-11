# Research: sources/llvm-project/clang/test/Driver/p.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/p.c`
Target-specific acceptance test for legacy `-p`. It asserts Linux x86_64 rejects it while OpenBSD and AIX accept it without an error; integration role is target-conditioned option validation, and risk is mostly diagnostic-policy churn.
