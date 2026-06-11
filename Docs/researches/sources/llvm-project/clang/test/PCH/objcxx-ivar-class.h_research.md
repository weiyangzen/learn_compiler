# Research: sources/llvm-project/clang/test/PCH/objcxx-ivar-class.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/objcxx-ivar-class.h`
Purpose: mixes C++ class-type ivars with Objective-C properties and synthesized accessors. `S` has user-declared special members; `C` stores `S position` as an ivar and exposes `@property(assign, nonatomic) S position`, then `@synthesize position`. Integration role is ObjC++ ivar/property serialization for nontrivial C++ object types.
