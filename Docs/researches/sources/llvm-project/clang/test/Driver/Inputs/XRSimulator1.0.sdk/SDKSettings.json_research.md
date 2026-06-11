# Research: sources/llvm-project/clang/test/Driver/Inputs/XRSimulator1.0.sdk/SDKSettings.json

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/Inputs/XRSimulator1.0.sdk/SDKSettings.json`
Purpose: simulator counterpart to the XROS device SDK. Important differences are `LLVMTargetTripleEnvironment: simulator`, `ClangRuntimeLibraryPlatformName: xrossim`, x86_64 support, and `BuildVersionPlatformID: 12`. Risk/study: useful for verifying simulator/device split in platform resolution.
