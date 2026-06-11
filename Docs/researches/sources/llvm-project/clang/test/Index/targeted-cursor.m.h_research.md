# Research: sources/llvm-project/clang/test/Index/targeted-cursor.m.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/targeted-cursor.m.h`
Purpose: Objective-C header fragment for targeted cursor coverage. Important declarations are interface `I`, method `-mm:` taking a block `void (^)(I*)`, and `-mm2:` taking `I*`; this gives the test suite Objective-C object and block-parameter shapes without implementation noise. Integration role: reusable header payload for cursor/index tests involving ObjC method signatures.
