# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-24.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-24.c`
- Purpose: negative stress test showing many vector-related constructs do not count as visible-vector-ABI exposure.
- Important symbols/config: allowed non-trigger cases include scalar `va_arg`, unused global vector function declaration, local static vector function `foo`, globally visible narrow vector variable `NarrowVecVar`, narrow vector parameters in `bar`, and wide vectors (`v8i32`) passed/returned indirectly plus single-element struct wrapping `v8i32`.
- Dependencies/integration: this is the main boundary-definition file for the vector ABI detector under `-fzvector`.
- Risks/study notes: especially important are the exclusions: wide vectors lowered via hidden pointers and narrow globally visible vectors under 16 bytes in certain contexts are not considered ABI-visible here. This file should be read together with the positive suite to understand exact policy.
