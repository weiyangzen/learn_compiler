# Research: sources/llvm-project/clang/test/Driver/modulemap-allow-subdirectory-search.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modulemap-allow-subdirectory-search.c`
- Purpose: tests Darwin-specific defaulting of module map subdirectory search based on SDK version.
- Important configuration: with macOS 15 SDK on Apple target, driver adds `-fno-modulemap-allow-subdirectory-search`; older SDK, non-Darwin target, or explicit override keep searching enabled.
- Dependencies/integration: uses `split-file` to create fake SDKs with `SDKSettings.json`; exercises driver logic that parses SDK metadata.
- Risks/study notes: behavior depends on SDK version discovery, not deployment target alone. The embedded JSON is part of the test surface.
