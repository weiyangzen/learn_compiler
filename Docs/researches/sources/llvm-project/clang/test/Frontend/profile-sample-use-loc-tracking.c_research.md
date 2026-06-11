# Research: sources/llvm-project/clang/test/Frontend/profile-sample-use-loc-tracking.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/profile-sample-use-loc-tracking.c`
Purpose: verifies `-fprofile-sample-use` forces location tracking in emitted IR similarly to remark flags. Important expectation is `!dbg` presence with `emissionKind: NoDebug`.
