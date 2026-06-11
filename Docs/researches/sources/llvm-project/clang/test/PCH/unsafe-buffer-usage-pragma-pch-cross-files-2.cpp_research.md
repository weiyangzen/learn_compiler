# Research: sources/llvm-project/clang/test/PCH/unsafe-buffer-usage-pragma-pch-cross-files-2.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/unsafe-buffer-usage-pragma-pch-cross-files-2.cpp`
Purpose: verifies an unsafe-buffer opt-out region can span from a PCH-provided header into a textually included second header, ending there. `foo()` in `header.h` should warn, while `bar()` in `header-2.h` is suppressed because it sits within the cross-file region. Risk is region state resetting at file boundaries after PCH load.
