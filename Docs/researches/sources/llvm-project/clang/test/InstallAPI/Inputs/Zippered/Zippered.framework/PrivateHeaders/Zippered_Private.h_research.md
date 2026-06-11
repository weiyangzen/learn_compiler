# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Zippered/Zippered.framework/PrivateHeaders/Zippered_Private.h

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Zippered/Zippered.framework/PrivateHeaders/Zippered_Private.h`
Purpose: private header testing Catalyst-vs-non-Catalyst type and symbol differences. Important symbols: target-dependent `extern a` type (`int` vs `long`) and `image` pointer type (`UIImage *` vs `NSImage *`). Dependencies: ObjC forward declarations and `__is_target_environment(macabi)`. Integration: forces private API extraction to account for per-target ABI/type variation. Risks/study: same symbol names with differing types are exactly the zippered edge case.
