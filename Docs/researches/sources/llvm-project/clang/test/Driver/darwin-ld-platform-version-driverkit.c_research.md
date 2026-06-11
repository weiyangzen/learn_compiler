# Research: sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-driverkit.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-driverkit.c`
Purpose: tests DriverKit linker flag selection between legacy `-driverkit_version_min` and new `-platform_version`. Important thresholds are linker version 520 and SDK JSON presence/workaround behavior. Role: protects DriverKit platform encoding, including arm64/arm64e special handling. Risk: DriverKit version mapping is non-obvious and tightly coupled to SDK metadata.
