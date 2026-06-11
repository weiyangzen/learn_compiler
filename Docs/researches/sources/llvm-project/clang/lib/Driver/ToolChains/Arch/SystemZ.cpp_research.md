# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/SystemZ.cpp

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/SystemZ.cpp`
Purpose: implements a small SystemZ driver policy layer for float ABI, target CPU selection, and a few feature toggles. Important symbols: `getSystemZFloatABI`, `getSystemZTargetCPU`, and `getSystemZTargetFeatures`; dependencies include build-time `CLANG_SYSTEMZ_DEFAULT_ARCH`, `ArgList`, and host CPU detection. Integration role: translates `-mhtm/-mvx/-msoft-float/-munaligned-symbols/-march` into backend features and target CPU defaults, with a z/OS-specific default CPU of `zEC12`. Risks/study notes: `-mfloat-abi=` is explicitly rejected while `-msoft-float` is accepted, so ABI surface is intentionally constrained; defaults depend on the build config header.
