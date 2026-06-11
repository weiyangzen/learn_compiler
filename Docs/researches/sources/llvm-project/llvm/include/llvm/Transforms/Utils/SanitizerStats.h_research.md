# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/SanitizerStats.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/SanitizerStats.h`
Purpose: declares sanitizer statistics instrumentation support. Important symbols: `kSanitizerStatKindBits`, `SanitizerStatKind`, and `SanitizerStatReport` with `create` for emitting counter increments and `finish` for finalizing module-level stats plus constructor registration. Dependencies include `Module`, `GlobalVariable`, `ArrayType`, `StructType`, `Constant`, and `IRBuilder`. Risk/study note: the enum bit-width must match compiler-rt runtime constants, making this header ABI-coupled to runtime support.
