# Research: sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-ios.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-ios.c`
Purpose: checks Darwin iOS platform-version emission. Key split is old linker `-iphoneos_version_min` vs new/lld `-platform_version ios ...`; simulator gets `ios-simulator`. Role: platform ABI/linker CLI contract. Risk: simulator vs device naming and SDK-version propagation.
