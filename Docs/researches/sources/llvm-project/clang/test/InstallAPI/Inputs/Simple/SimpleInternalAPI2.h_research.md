# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/SimpleInternalAPI2.h

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/SimpleInternalAPI2.h`
Purpose: declares the internal Objective-C class and sets the ordering macro expected by `SimpleInternalAPI.h`. Important symbols: `SimpleInternalAPI : NSObject`, `__attribute__((objc_exception))`, and `#define HAVE_SEEN_PROJECT_HEADER_FIRST 1`. Dependencies: Foundation/ObjC runtime. Integration: acts as the “project header first” include. Risk/study: order-dependent macro side effect is the whole test surface.
