# Research: sources/llvm-project/clang/test/Sema/Inputs/MacOSX11.0.sdk/SDKSettings.json

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/MacOSX11.0.sdk/SDKSettings.json`
Purpose: mock SDK settings for macOS 11.0 plus `iosmac`/Mac Catalyst. Key fields are dual targets in `SupportedTargets`, their triples and deployment windows, and `VersionMap` between `macOS` and `iOSMac`. Role: enables tests around Apple target inference and deployment validation without a real SDK.
