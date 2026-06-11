# Research: sources/llvm-project/clang/test/CodeGen/pragma-cx-limited-range.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pragma-cx-limited-range.c`
Purpose: exhaustively checks `_Complex float` multiply/divide lowering under `#pragma STDC CX_LIMITED_RANGE` and different `-complex-range` modes (`basic`, `improved`, `promoted`, `full`). Important symbols are `pragma_on_*`, `pragma_off_*`, and `pragma_default_*`; dependencies are compiler complex-arithmetic expansion routines such as `__mulsc3`/`__divsc3`. Integration role: this is a semantic lowering matrix for complex math accuracy/performance modes; risk is high because it locks exact expansion strategy per mode.
