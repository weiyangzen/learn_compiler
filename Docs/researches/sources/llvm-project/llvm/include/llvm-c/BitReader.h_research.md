# Research: sources/llvm-project/llvm/include/llvm-c/BitReader.h

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/include/llvm-c/BitReader.h`
Purpose: declares the C ABI for reading LLVM bitcode into modules, including current and deprecated entry points.
Important symbols/configuration: deprecated `LLVMParseBitcode`, `LLVMParseBitcode2`, `LLVMGetBitcodeModule`, `LLVMGetBitcodeModule2`; preferred context-aware `LLVMParseBitcodeInContext2`, `LLVMGetBitcodeModuleInContext2`.
Dependencies: `Deprecated.h`, `ExternC.h`, `Types.h`, `Visibility.h`.
Integration role: compatibility layer for non-C++ frontends/tools that need eager or lazy bitcode loading.
Risks: mixture of old global-context and new context-aware APIs can mislead users; ownership differs for lazy module reads (`MemBuf` taken only on successful read).
Study notes: the key migration theme is “avoid global context”; the header preserves legacy ABI while steering callers to context-specific APIs.
