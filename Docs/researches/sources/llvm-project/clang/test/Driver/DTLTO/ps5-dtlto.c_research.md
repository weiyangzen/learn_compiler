# Research: sources/llvm-project/clang/test/Driver/DTLTO/ps5-dtlto.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/DTLTO/ps5-dtlto.c`
Purpose: PS5-specific DTLTO forwarding test, same feature area as `dtlto.c` but expecting `prospero-lld` and different non-LTO behavior. Important difference: on PS5, distributor arguments are forwarded even without `-flto=thin`. Risk/study: documents target-specific divergence in driver behavior that could be easy to erase accidentally during refactors.
