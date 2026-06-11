# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/builtin-alias-error.c

Source group: `group-005167-6565ce284be0`
Grouped report: `Docs/researches/groups/group-005167-6565ce284be0_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/builtin-alias-error.c`
- Purpose: exhaustive `-verify` diagnostic suite for LSX builtin aliases, ensuring immediate operands obey target-specific constant/range restrictions.
- Important symbols/config: `#include <lsxintrin.h>` exposes `__lsx_*` aliases. Each wrapper function calls one intrinsic three ways: low out-of-range, high out-of-range, and non-constant `var`, with inline `expected-error` annotations. The `RUN:` line uses `-triple loongarch64 -target-feature +lsx -verify`.
- Dependencies: Clang’s `-verify` harness, LSX intrinsic headers, builtin semantic checking for immediates, lane indices, offsets, and signed/unsigned ranges.
- Integration role: regression lock for frontend builtin validation, especially that header aliases forward to `__builtin_lsx_*` with the correct operand constraints and diagnostic text.
- Risks: very sensitive to exact wording and numeric formatting in diagnostics. The file is large and repetitive, so maintenance errors are easy; one visible annotation near `vmini_h` has an extra `}` in the comment, which is worth checking if this test ever misparses.
- Study notes: the file doubles as a map of LSX immediate domains: bit widths for shifts/rotates, signed `[-16, 15]` compare/max/min immediates, byte-offset windows for loads/stores, lane-index bounds by element width, and larger literal ranges for `vldi`/`vrepli`.
