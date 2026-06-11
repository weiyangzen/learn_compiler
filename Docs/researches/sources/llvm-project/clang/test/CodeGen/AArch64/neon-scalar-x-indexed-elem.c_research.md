# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-scalar-x-indexed-elem.c

Source group: `group-005109-ea40950039cd`
Grouped report: `Docs/researches/groups/group-005109-ea40950039cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-scalar-x-indexed-elem.c`
- Purpose: Unconstrained CodeGen coverage for scalar-by-lane and one-lane-vector indexed-element Neon intrinsics, including multiply, fused multiply-add/sub, and saturating doubling multiply families.
- Important symbols/configuration: checks `vmuls/vmuld`, `vmulx*`, `vfma/vfms*`, `vqdmull*`, `vqdmulh*`, `vqrdmulh*`, `vqdmlal*`, and `vqdmlsl*`; lane access appears as `extractelement`, while some ops lower to target intrinsics like `llvm.aarch64.neon.fmulx.*`, `sqdmull`, `sqdmulh`, `sqrdmulh`, `sqadd`, and `sqsub`.
- Dependencies: `arm_neon.h`; `-target-cpu cyclone`; some tests explicitly build constants with `vcreate_f64` and `vcombine_f64` to exercise constant-foldable lane plumbing.
- Integration role: Covers a tricky surface where scalar APIs are implemented on top of vector lane extraction and where single-lane vectors use ABI-motivated bitcasts/insertelement patterns.
- Risks/study notes: Mostly positive-path lowering; it does not test bad lane indices. The scalar/vector mixing and repeated `<1 x double>` coercions are the main study points if investigating ABI-sensitive regressions.
