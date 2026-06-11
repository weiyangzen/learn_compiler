# Research: sources/llvm-project/llvm/lib/Analysis/TargetLibraryInfo.cpp

Source group: `group-006260-6bfb08bc07c6`
Grouped report: `Docs/researches/groups/group-006260-6bfb08bc07c6_research.md`

## `sources/llvm-project/llvm/lib/Analysis/TargetLibraryInfo.cpp`
- Purpose: encodes target/runtime-library knowledge: available libc/libm/libc++ entry points, alternate names, vector-library mappings, and prototype validation.
- Important symbols: `TargetLibraryInfoImpl`, `initializeBase`, `initializeLibCalls`, `getLibFunc` overloads, `isValidProtoForLibFunc`, vector mapping helpers (`addVectorizableFunctionsFromVecLib`, `getVectorMappingInfo`, `getWidestVF`), and wrapper/new-PM analysis classes.
- Dependencies/configuration: driven heavily by `Triple`, generated tables from `TargetLibraryInfo.inc`, `VecFuncs.def`, module flags like `wchar_size`, and selected `VectorLibrary`.
- Integration role: a core target-analysis service consumed by optimizations that want to recognize/simplify library calls or substitute vector library variants safely.
- Risks: logic is large and policy-heavy; correctness depends on exhaustive per-platform availability tables and prototype validation. Global assumptions like address-space-0 `size_t` sizing or C-compatible calling conventions are explicit compromises.
- Study notes: separate three concerns when reading: availability bits, name remapping, and prototype checking. The per-OS `setUnavailable` policy dominates this file.
