# Research: sources/llvm-project/clang/include/clang/Basic/DarwinSDKInfo.h

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/DarwinSDKInfo.h`
Models parsed Darwin `SDKSettings.json` data plus inferred fallback SDK metadata. The main types are `DarwinSDKInfo`, nested `SDKPlatformInfo`, compact key type `OSEnvPair`, and `RelatedTargetVersionMapping`, which can remap availability/deployment versions across related targets like macOS, Mac Catalyst, watchOS, and tvOS; public APIs expose platform support checks, platform prefixes, version mapping lookup, and parsing entry points. Dependencies include LLVM JSON, VFS, `VersionTuple`, `Triple`, and `Expected`, making this a driver/platform-configuration interface rather than a pure AST header. Risks cluster around version mapping correctness and partial parse failure: missing or malformed mappings can alter deployment-target reasoning, availability remapping, and SDK compatibility behavior.
