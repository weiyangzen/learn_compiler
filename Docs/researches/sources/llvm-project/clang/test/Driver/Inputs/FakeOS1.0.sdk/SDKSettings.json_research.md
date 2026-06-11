# Research: sources/llvm-project/clang/test/Driver/Inputs/FakeOS1.0.sdk/SDKSettings.json

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/Inputs/FakeOS1.0.sdk/SDKSettings.json`
Purpose: synthetic SDK used to test custom platform/version-map handling. Important fields are `SupportedTargets.fakeos`, `ClangRuntimeLibraryPlatformName`, and `VersionMap` translating `fakeOS` to iOS versions. Risk/study: not a real platform, so parser behavior rather than platform semantics is the point.
