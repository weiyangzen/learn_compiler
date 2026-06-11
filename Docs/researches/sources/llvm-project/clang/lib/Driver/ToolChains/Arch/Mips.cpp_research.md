# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/Mips.cpp

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/Mips.cpp`
Purpose: the MIPS driver policy engine for joint CPU/ABI resolution, float ABI, PIC/abicalls behavior, ISA extensions, NaN/ABS mode, FPXX/FP64 handling, and indirect-jump hazard support. Important symbols: `getMipsCPUAndABI`, `getMIPSTargetFeatures`, `getMipsFloatABI`, `getMipsABILibSuffix`, `getGnuCompatibleMipsABIName`, `getIEEE754Standard`, `shouldUseFPXX`, and `supportsIndirectJumpHazardBarrier`; dependencies include `CommonArgs` feature helpers, `Driver`, and the triple. Integration role: this file translates a large matrix of MIPS frontend flags into backend feature strings and GNU-tool-compatible ABI naming. Risks/study notes: CPU and ABI are intentionally co-resolved, so option precedence is subtle; many states are warnings rather than hard failures (`mabicalls` vs PIC, unsupported NaN/ABS mode); feature ordering matters for later overrides; defaults vary by vendor/OS/subarch.
