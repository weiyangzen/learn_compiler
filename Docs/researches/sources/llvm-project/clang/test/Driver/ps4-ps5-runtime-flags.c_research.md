# Research: sources/llvm-project/clang/test/Driver/ps4-ps5-runtime-flags.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/ps4-ps5-runtime-flags.c`
Purpose: validates which profiling runtime is linked on PS4 versus PS5 under many profiling flag combinations. Important symbols are `--dependent-lib=libclang_rt.profile-x86_64.a` for PS4 and `--dependent-lib=libclang_rt.profile_nosubmission.a` for PS5, with many toggling cases for `--coverage`, `-fprofile-arcs`, `-fprofile-generate`, `-fprofile-instr-generate`, and `-fcs-profile-generate`. Integration role: regression suite for runtime-library selection logic under overlapping profiling modes. Risk/study note: precedence/last-option-wins behavior is the subtle part.
