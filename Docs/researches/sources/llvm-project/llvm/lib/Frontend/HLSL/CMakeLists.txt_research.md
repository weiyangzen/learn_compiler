# Research: sources/llvm-project/llvm/lib/Frontend/HLSL/CMakeLists.txt

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/HLSL/CMakeLists.txt`
- Defines `LLVMFrontendHLSL` from cbuffer, binding, resource, root-signature, and validation sources.
- Exposes headers from both `llvm/Frontend` and `llvm/Frontend/HLSL`.
- Declares dependency on generated intrinsics (`intrinsics_gen`) and links `BinaryFormat`, `Core`, and `Support`.
- Integration role: this is the packaging unit for HLSL-specific frontend utilities, metadata handling, and DXIL/root-signature support.
