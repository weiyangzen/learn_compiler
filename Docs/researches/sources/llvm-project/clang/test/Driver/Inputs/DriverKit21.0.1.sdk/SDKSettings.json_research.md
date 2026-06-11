# Research: sources/llvm-project/clang/test/Driver/Inputs/DriverKit21.0.1.sdk/SDKSettings.json

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/Inputs/DriverKit21.0.1.sdk/SDKSettings.json`
Purpose: fake Apple SDK metadata modeling DriverKit 21.0.1, including deployment range and search paths. Important configuration includes `SupportedTargets.driverkit`, triple components, `BuildVersionPlatformID`, and comments noting this is the first separate DriverKit platform. Risk/study: driver tests depend on this schema and on the historically unusual 21.0.1 version mapping.
