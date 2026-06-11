# Research: sources/llvm-project/clang/test/PCH/method_pool.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/method_pool.h`
Helper Objective-C header for `method_pool.m`; it seeds a method pool with two interfaces sharing `instMethod:` but with different return types. Significant detail is preserved whitespace and concrete `@implementation` bodies, which likely matter for location-sensitive diagnostics in the consuming test. Integration role is Objective-C method lookup/PCH serialization.
