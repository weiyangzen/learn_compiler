# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-shift-right.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-shift-right.c`
Purpose: exhaustive semantic test for right-shift immediate ranges across plain, rounding, accumulate, narrow, saturating, saturating-rounding, insert, and polynomial NEON intrinsics.

Important symbols/configuration: ranges differ from left shifts: most right-shift families require `[1, bits]`, so `0` is invalid. The file covers `vshr*`, `vrshr*`, `vsra*`, `vrsra*`, `vshrn*`, `vqshrn*`, `vqshrun*`, `vqrshrn*`, `vqrshrun*`, `vrshrn*`, `vsri*`, and scalar helpers such as `vqshrund_n_s64` or `vrsrad_n_u64`. Narrowing families use destination-width-derived upper bounds, e.g. `s16 -> s8` accepts `[1,8]`.

Dependencies/integration: `<arm_neon.h>` plus `-verify`. This is one of the densest immediate-range suites and likely guards a large amount of table-driven builtin metadata.

Risks/study notes: very high breadth but still purely diagnostic; it will not catch wrong codegen for legal immediates. The repeated `[1, N]` pattern is important because it differs from left-shift families’ `[0, N-1]`.
