# Research: sources/llvm-project/clang/test/Driver/hexagon-hvx-ieee-fp.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/hexagon-hvx-ieee-fp.c`
Purpose: tests the Hexagon HVX IEEE FP feature flag. Important behavior: `-mhvx-ieee-fp` adds `+hvx-ieee-fp`, `-mno-hvx-ieee-fp` removes it, and diagnostics require both HVX enabled and HVX version `v68+`. Integration role: target-feature derivation plus argument validation.
