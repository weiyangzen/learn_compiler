# Research: sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-nullability.h

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-nullability.h`
Objective-C nullability fixture with `NS_ASSUME_NONNULL_BEGIN/END`, `NSObject`/`NSString`/`NSDictionary` family declarations, and a mix of explicitly nullable, nonnull, and implicitly nonnull APIs. It integrates with nullability analyzer tests by providing realistic Cocoa-style signatures, keyed subscripting, protocols, and global functions like `NSSystemFunctionTakingNonnull`. Main risk is that analyzer expectations depend on these annotations exactly; the classes are declaration-only and not semantic implementations.
