# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-dot-product.c

Source group: `group-005107-9f492692867f`
Grouped report: `Docs/researches/groups/group-005107-9f492692867f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-dot-product.c`
Purpose: verifies Armv8.2-A dot-product ACLE intrinsics with `+dotprod`, covering signed/unsigned base forms and lane/laneq indexed variants. Key symbols are `vdot_*`/`vdotq_*` wrappers; checks expect direct calls to `llvm.aarch64.neon.udot.*` and `llvm.aarch64.neon.sdot.*`, while indexed forms are normalized through `bitcast` plus `shufflevector` lane replication before the intrinsic call. Dependencies are `arm_neon.h`, AArch64 target registration, `+neon +dotprod`, and `opt -passes=instcombine`, which matters because the expected IR is post-canonicalization. Integration role: this file proves Clang handles both feature gating and ACLE lane-selection semantics correctly before handing work to backend-specific dot-product intrinsics. Risks/study notes: lane immediates are hard-coded, so the tests mostly validate constant-index lowering; if IR combine rules around bitcasts/shuffles shift, these checks can fail without a real semantic regression.
