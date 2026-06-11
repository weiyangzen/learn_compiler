# Research: sources/llvm-project/clang/test/ExtractAPI/platform-serialization.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/platform-serialization.c`
Checks target-triple to platform metadata lowering for `arm64-apple-ios17.1-macabi`. Important assertions are `environment: "macabi"`, `operatingSystem.name: "ios"`, and normalized minimum version `14.0.0`, all emitted under `platform`. Risk: this pins Clang’s platform canonicalization rules, which may change if target normalization changes.
