# Research: sources/llvm-project/clang/test/Driver/darwin-ld-samplepgo.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-ld-samplepgo.c`
Purpose: verifies Darwin LTO links propagate sample-profile use to the linker plugin via `-mllvm -sample-profile-file=...`, and that `-fno-profile-sample-use` suppresses it. Role: PGO/LTO integration contract. Risk: profile-use state can desynchronize between compile and link phases.
