# Research: sources/llvm-project/clang/test/CodeGen/pgo-sample.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pgo-sample.c`
Purpose: tiny pass-manager test for sample PGO, checking that `SimplifyCFGPass` and `SampleProfileLoaderPass` appear. Important symbol is `func`; dependency is `-fprofile-sample-use`. Integration role: confirms sample-profile pipeline hookup, with minimal semantic surface; risk is only pass-name/pipeline churn.
