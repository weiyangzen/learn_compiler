# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-apple-m4.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-apple-m4.c`
Apple M4 extension table with broad modern server/workstation features plus SME/SME2 and related matrix extensions. The embedded `FIXME` comments are important study notes: the test knowingly accepts currently over-reported `FEAT_MPAM` and `FEAT_SEL2`, so it is both a regression test and a record of known modeling inaccuracies.
