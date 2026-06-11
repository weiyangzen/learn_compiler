# Research: sources/llvm-project/clang/test/Driver/DTLTO/lit.local.cfg

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/DTLTO/lit.local.cfg`
Purpose: injects `%llvm-driver` substitution for tests to know whether the current build uses the llvm driver. Important config is a single substitution keyed off the `llvm-driver` available feature. Integration role: parameterizes helper output and expected forwarded args. Risk/study: tiny but central to making the DTLTO tests portable across driver modes.
