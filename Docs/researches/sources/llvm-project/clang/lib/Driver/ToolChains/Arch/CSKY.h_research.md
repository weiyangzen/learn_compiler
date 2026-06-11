# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/CSKY.h

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/CSKY.h`
Purpose: declares the CSKY-specific driver helpers and its local `FloatABI` enum. Important API: `getCSKYFloatABI`, `getCSKYTargetFeatures`, and `getCSKYArchName`; these are the only visible entry points for CSKY option lowering. Study note: the surface is intentionally small, so most CSKY behavior is concentrated in the `.cpp` and in `CSKYToolChain.cpp`.
