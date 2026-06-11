# Research: sources/llvm-project/clang/test/CodeGen/X86/xop-builtins-cmp.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/xop-builtins-cmp.c`
Purpose: Verify XOP comparison intrinsics lower to vector compares plus sign-extension masks, or to constant all-zero/all-ones results for FALSE/TRUE forms. Important symbols/config: exhaustive families `_mm_comlt/comle/comgt/comge/comeq/comneq/comfalse/comtrue_*` over signed/unsigned element widths. Dependencies/integration: `<x86intrin.h>` with `+xop`; checks generic LLVM `icmp`/`sext` patterns rather than target intrinsics for many compare forms. Risks/study notes: broad semantic matrix; good reference for which XOP compare intrinsics are pure frontend compositions.
