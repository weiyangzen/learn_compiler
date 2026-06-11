# Research: sources/llvm-project/clang/lib/Basic/DarwinSDKInfo.cpp

Source group: `group-004850-8a4d83f79201`
Grouped report: `Docs/researches/groups/group-004850-8a4d83f79201_research.md`

## `sources/llvm-project/clang/lib/Basic/DarwinSDKInfo.cpp`
Parser and compatibility logic for Darwin `SDKSettings.json` metadata.

Important symbols:
- `RelatedTargetVersionMapping::map` and `parseJSON` implement version remapping between related Apple platforms.
- Helpers parse Xcode platform names, derive LLVM OS/environment pairs, synthesize legacy platform info when modern `SupportedTargets` is absent, and extract version fields.
- `DarwinSDKInfo::parseDarwinSDKSettingsJSON(...)` builds a `DarwinSDKInfo` from JSON, including supported target triples and cross-platform version maps.
- `clang::parseDarwinSDKInfo(...)` reads `SDKSettings.json` from a VFS-backed SDK root and returns either parsed info, `nullopt` if absent, or an error if invalid.

Dependencies/integration:
- Uses LLVM JSON, VFS, `MemoryBuffer`, path utilities, triples, and `VersionTuple`.
- Supplies SDK metadata needed by Darwin target/toolchain logic.

Risks/study notes:
- Mixed support for modern and legacy SDK formats increases complexity.
- Version-map parsing is selective and currently specialized for known Apple platform relationships.
- Missing/invalid fields usually degrade to `nullopt` or hard errors depending on stage.
