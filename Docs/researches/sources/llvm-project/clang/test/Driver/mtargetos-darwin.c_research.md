# Research: sources/llvm-project/clang/test/Driver/mtargetos-darwin.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/mtargetos-darwin.c`
- Purpose: validates `-mtargetos=` parsing into Darwin triples and incompatibility with other OS-version options.
- Important configuration: maps `macos11`, `ios14`, `ios14-simulator`, `ios14-macabi`, `tvos14`, `watchos7.1`, `visionos1` to specific triples; rejects mixing with `-target` or `-miphoneos-version-min`, invalid OS names, and missing versions.
- Dependencies/integration: Darwin-only target parsing.
- Risks/study notes: explicit version formatting to three components is part of the expected output.
