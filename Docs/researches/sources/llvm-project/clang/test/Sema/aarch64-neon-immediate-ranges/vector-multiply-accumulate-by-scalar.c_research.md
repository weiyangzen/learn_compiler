# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-accumulate-by-scalar.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-accumulate-by-scalar.c`
Purpose: semantic test for AArch64 NEON lane-immediate validation on multiply-accumulate intrinsics. It compiles with `%clang_cc1`, `-target-feature +neon`, `-ffreestanding`, and `-verify`, so the file is purely diagnostic-driven.

Important symbols/configuration: five test functions cover signed/unsigned integer and `f32` families. The core intrinsics are `vmla*`, `vmlaq*`, `vmlal*`, and their `lane`, `laneq`, `high_lane`, and `high_laneq` variants. Each call pattern checks valid lower/upper bounds and two invalid immediates (`-1` and one past the max), with `expected-error-re` enforcing the exact range diagnostic.

Dependencies/integration: depends on `<arm_neon.h>` and the AArch64 registered target. It exercises Clang’s intrinsic wrappers plus builtin immediate-range checking, not codegen.

Risks/study notes: coverage is broad but repetitive; if a wrapper’s lane metadata changes, many diagnostics fail at once. The range pattern is type-width-driven: 4-lane halfword vectors use `[0,3]`, 8-lane halfword vectors use `[0,7]`, 2-lane word vectors use `[0,1]`, 4-lane word vectors use `[0,3]`.
