# Research: sources/llvm-project/clang/test/Integration/thinlto_profile_sample_accurate.c

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Integration/thinlto_profile_sample_accurate.c`
Purpose: verifies `-fprofile-sample-accurate` survives ThinLTO and is visible on emitted IR. Important symbols/config: empty `foo`, ThinLTO pipeline commands, and `FileCheck` for `"profile-sample-accurate"`. Dependencies: `llvm-lto` and IR emission. Integration: tests driver/cc1/LTO flag plumbing. Risks/study: very narrow surface; failures likely mean attribute propagation regressed.
