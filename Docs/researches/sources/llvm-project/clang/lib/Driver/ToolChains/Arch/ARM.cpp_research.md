# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/ARM.cpp

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/ARM.cpp`
Purpose: central ARM (non-AArch64) driver helper implementation that turns `-mcpu/-march/-mfpu/-mfloat-abi/-mtp-mode/-mthumb/...` plus triple state into normalized triple fields and LLVM target feature strings. Important symbols: `getARMTargetFeatures`, `setArchNameInTriple`, `setFloatABIInTriple`, `getARMFloatABI`, `getReadTPMode`, `appendBE8LinkFlag`, and the validation helpers `checkARMArchName`/`checkARMCPUName`; dependencies are `Driver`, `ArgList`, `llvm::Triple`, `llvm::ARM::*` parsers, and host CPU queries for `native`. Integration role: this is the policy layer between user flags and backend feature bits, and it is also consumed by bare-metal linking (`appendBE8LinkFlag`, `isARMEABIBareMetal`). Risks/study notes: behavior is highly order-sensitive because features are accumulated/overridden in vector order and reverse-searched later; assembler mode (`ForAS`) has separate `-Wa` parsing paths; defaults vary by OS/profile/subarch; several compatibility quirks are preserved intentionally (`goto`-based fp16 handling, crypto/FPU fallback logic, Windows/Darwin/Fuchsia Thumb defaults).
