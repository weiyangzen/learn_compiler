# Research: sources/llvm-project/clang/test/Driver/Inputs/MacOSX10.15.sdk/SDKSettings.json

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/Inputs/MacOSX10.15.sdk/SDKSettings.json`
Purpose: legacy macOS SDK fixture with both `macosx` and `iosmac` targets plus version mapping between macOS and Mac Catalyst. Important config includes older triples (`macosx`, `ios`+`macabi`) and historical comments about the 10.15.1 SDK being labeled 10.15. Risk/study: useful for studying backward-compatibility logic around Apple SDK metadata irregularities.
