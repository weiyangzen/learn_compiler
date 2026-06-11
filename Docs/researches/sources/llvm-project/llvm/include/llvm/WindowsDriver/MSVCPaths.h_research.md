# Research: sources/llvm-project/llvm/include/llvm/WindowsDriver/MSVCPaths.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/WindowsDriver/MSVCPaths.h`
- Purpose: declarations for discovering MSVC toolchains and Windows SDK layout details.
- Important symbols: `SubDirectoryType`, `ToolsetLayout`, architecture-to-subdir helpers, `getSubDirectoryPath`, `useUniversalCRT`, `getWindowsSDKDir`, `getUniversalCRTSdkDir`, `findVCToolChainVia*`.
- Dependencies/config: depends on `Triple::ArchType`, VFS, optional command-line/environment inputs, and mutable output strings/versions.
- Integration role: path-discovery utility used by Windows driver/toolchain setup code.
- Risks: multiple discovery paths (command line, environment, Setup Config, registry) imply precedence complexity. API returns mostly `bool` plus out-params, so failure causes are opaque at this layer.
- Study notes: `ToolsetLayout` encodes concrete historical layout differences (`OlderVS`, `VS2017OrNewer`, `DevDivInternal`), which is central to how path assembly works.
