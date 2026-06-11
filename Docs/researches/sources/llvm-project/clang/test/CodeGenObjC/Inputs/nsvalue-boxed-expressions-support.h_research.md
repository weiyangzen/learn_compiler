# Research: sources/llvm-project/clang/test/CodeGenObjC/Inputs/nsvalue-boxed-expressions-support.h

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenObjC/Inputs/nsvalue-boxed-expressions-support.h`
- Purpose: support header for boxed-expression codegen tests using `NSValue`.
- Key items: `BOXABLE` structs `NSRange`, `NSPoint`, `NSSize`, `NSRect`, `CGPoint`, `CGSize`, `CGRect`, `NSEdgeInsets`; `NSValue +valueWithBytes:objCType:`.
- Role/risk/study: the important piece is `__attribute__((objc_boxable))`, which drives boxed-expression eligibility.
