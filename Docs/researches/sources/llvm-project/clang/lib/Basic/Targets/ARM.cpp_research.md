# Research: sources/llvm-project/clang/lib/Basic/Targets/ARM.cpp

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/ARM.cpp`
- Purpose: Implements AArch32/Thumb target semantics: ABI selection, architecture parsing, atomics, macro emission, feature parsing, builtin registration, asm constraints, and many OS-specific target subclasses.
- Important symbols/config: `setABIAAPCS()` / `setABIAPCS()` establish layout differences; `setArchInfo()` and `setAtomic()` cache parser-derived architecture state; `handleTargetFeatures()` translates feature strings into `FPU`, `MVE`, crypto, DSP, PAC/BTI, BF16, CDE, division, and alignment flags; `getTargetDefines()` emits the ARM ACLE macro surface and ABI/mode macros.
- Dependencies/integration: depends on `llvm::ARM` target parser for arch/profile/version/CPU/FPU/extensions/branch-protection; generated builtin shards come from NEON, FP16, MVE, CDE, and ARM builtin tables; integrates with Darwin, Windows, MinGW, Cygwin, and target attributes.
- Risks: architecture/ABI interactions are dense, especially ARM vs Thumb mode, soft-float ABI, Neon/VFP distinctions, and M-profile restrictions; feature parsing is hand-maintained and includes compatibility hacks like `+soft-float-abi` and `+arm`/`+thumb` remapping.
- Study notes: the main mental model is arch cache -> ABI choice -> feature map -> macro emission; compare this file with AArch64.cpp to see how Clang keeps ACLE behavior parallel across 32-bit and 64-bit ARM.
