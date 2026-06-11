# Research: sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-objc.h

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-objc.h`
Broad ObjC/CoreFoundation simulator used by many analyzer tests. It provides Cocoa object/protocol declarations, `NSLog`, `NSString`, `NSData`, `NSMutableString`, CF dictionary/string creation APIs, block-taking functions, `NSPointerArray`, constants, and no-copy initializers that often imply ownership transfer. Integration role is to emulate Apple SDK signatures closely enough for the analyzer’s name- and selector-based modeling; risk is these are ABI-shaped declarations, not faithful runtime behavior.
