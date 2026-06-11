# Research: sources/llvm-project/clang/test/Driver/arm-float-abi.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-float-abi.c`
Purpose: validates target-specific acceptance/rejection of `-mfloat-abi` on Apple iOS/watchOS and Android ARM targets. Key behaviors are hard-float rejection on iOS/Android, soft/softfp acceptance on Android, and watchOS requiring hard float; study note: this is mostly diagnostic policy around triples, not feature emission.
