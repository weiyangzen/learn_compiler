# Research: sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-malloc.h

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-malloc.h`
System-header stub for malloc-family and related Objective-C ownership APIs. Core symbols are `malloc`, `calloc`, `free`, `alloca`; under `__OBJC__` it imports `system-header-simulator-objc.h` and declares `NSData`-style no-copy wrappers plus a `Wrapper` implementation that forwards to `freeWhenDone:1`. Integration role is to exercise analyzer ownership transfer heuristics, especially “no-copy” ObjC constructors; risk is intentional incompleteness and behavior-by-name rather than real implementation.
