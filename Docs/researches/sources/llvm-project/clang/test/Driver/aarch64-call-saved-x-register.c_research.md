# Research: sources/llvm-project/clang/test/Driver/aarch64-call-saved-x-register.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-call-saved-x-register.c`
Purpose: validates `-fcall-saved-xN` options map to `+call-saved-xN` target features for allowed registers x8-x15 and x18. Important integration is both individual and combined flag emission. Risk/study: ABI-affecting register reservation behavior at driver level.
