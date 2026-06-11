# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/CSKY.cpp

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/CSKY.cpp`
Purpose: parses CSKY `-march/-mcpu/-mfloat-abi/-mfpu` options into an arch name and feature vector. Important symbols: `getCSKYArchName`, `getCSKYFloatABI`, `getCSKYTargetFeatures`, plus local `getCSKYFPUFeatures` which clears prior FPU features before adding the new FPU selection; dependencies are the CSKY target parser, `Driver` diagnostics, and `ArgList`. Integration role: this is the architecture-policy layer the CSKY toolchain uses before invoking the backend/linker. Risks/study notes: `-march` and `-mcpu` must agree or diagnostics fire; defaulting is hardcoded to `ck810`; feature cleanup is manual and therefore brittle if parser feature names change.
