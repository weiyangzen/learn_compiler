# Research: sources/llvm-project/clang/test/Headers/arm-acle-no-direct-include.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/arm-acle-no-direct-include.c`
- Purpose: Checks Windows/MSVC inclusion policy: `<intrin.h>` should expose ARM ACLE-style intrinsics without users including `<arm_acle.h>` directly.
- Notes: The preprocessor output check for `void __yield(void);` makes this a header-surface test, not an IR test; integration concern is avoiding duplicate or forbidden direct includes in MSVC mode.
