# Research: sources/llvm-project/clang/test/Driver/clang-offload-bundler-standardize.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/clang-offload-bundler-standardize.c`
- Purpose: verifies standardized target IDs during offload unbundling.
- Key coverage: exact compatibility matches for `hip-amdgcn` `gfx906/gfx908` and `hip-spirv64 ... amdgcnspirv`.
- Dependencies/integration: `clang-offload-bundler`, debug-only compatibility logging, trivial host object generation.
- Risks/study notes: a focused target-ID normalization test; exact spelling is the contract.
