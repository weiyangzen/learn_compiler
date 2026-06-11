# Research: sources/llvm-project/clang/test/Driver/ios-simulator-arcruntime.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/ios-simulator-arcruntime.c`
Purpose: checks that Objective-C ARC runtime selection follows simulator/device OS version settings for iOS/tvOS/watchOS. Important symbols are the checked normalized triples and `-fobjc-runtime=` values; integration role is Darwin platform/version mapping into ObjC runtime defaults. Risk: test ties runtime spelling directly to deployment-version lowering.
