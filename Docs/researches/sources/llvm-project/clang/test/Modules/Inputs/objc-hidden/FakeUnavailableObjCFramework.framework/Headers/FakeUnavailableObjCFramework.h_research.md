# Research: sources/llvm-project/clang/test/Modules/Inputs/objc-hidden/FakeUnavailableObjCFramework.framework/Headers/FakeUnavailableObjCFramework.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/objc-hidden/FakeUnavailableObjCFramework.framework/Headers/FakeUnavailableObjCFramework.h`
Includes `<X.h>` then declares unavailable `UnavailableObjCClass : NSObject`. Role is hidden/unavailable ObjC module visibility test. Risk/study: absurd availability versions intentionally force unavailability.
