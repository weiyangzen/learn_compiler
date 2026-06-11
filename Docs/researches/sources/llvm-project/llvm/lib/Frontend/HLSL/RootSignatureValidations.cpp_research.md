# Research: sources/llvm-project/llvm/lib/Frontend/HLSL/RootSignatureValidations.cpp

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/HLSL/RootSignatureValidations.cpp`
- Pure validation/helper routines for HLSL root-signature values and range arithmetic.
- Encodes spec rules for version support, register/register-space legality, root-descriptor and descriptor-range flag compatibility by version, static-sampler flag legality, numeric bounds (`MipLODBias`, anisotropy, LOD), and offset overflow detection.
- `verifyDescriptorRangeFlag` contains the densest logic: it separates sampler vs non-sampler behavior, enforces mutual exclusivity for data and descriptor flags, and models version-1 metadata compatibility explicitly.
- `computeRangeBound` computes inclusive upper bounds, with `NumDescriptorsUnbounded` as a sentinel path.
- Risks/study notes: correctness here is spec-sensitive and bitmask-heavy; comments note reserved register-space ranges and unversioned metadata behavior, so tests should pin edge cases like unbounded ranges, overflow boundaries, and mutually exclusive flags.
