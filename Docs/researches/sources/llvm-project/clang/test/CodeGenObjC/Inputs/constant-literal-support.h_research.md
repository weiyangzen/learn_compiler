# Research: sources/llvm-project/clang/test/CodeGenObjC/Inputs/constant-literal-support.h

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenObjC/Inputs/constant-literal-support.h`
- Purpose: support header defining Objective-C classes used by constant literal codegen tests.
- Key items: `NSNumber`, `NSArray`, `NSDictionary`, `NSString`, protocols, plus “constant” subclasses `NSConstantIntegerNumber`, `NSConstantFloatNumber`, `NSConstantDoubleNumber`, `NSConstantArray`, `NSConstantDictionary` with exposed ivar layouts.
- Role/risk/study: ABI-relevant because literal codegen may hardcode these ivar shapes/class interfaces in test expectations.
