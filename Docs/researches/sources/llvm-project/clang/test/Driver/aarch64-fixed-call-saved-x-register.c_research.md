# Research: sources/llvm-project/clang/test/Driver/aarch64-fixed-call-saved-x-register.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-fixed-call-saved-x-register.c`
Purpose: validates `-ffixed-x18` and `-fcall-saved-x18` can coexist, emitting both `+reserve-x18` and `+call-saved-x18`. Risk/study: checks feature combination, not exclusivity.
