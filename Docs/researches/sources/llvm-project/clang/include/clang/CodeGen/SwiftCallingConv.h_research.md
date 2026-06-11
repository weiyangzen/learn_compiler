# Research: sources/llvm-project/clang/include/clang/CodeGen/SwiftCallingConv.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CodeGen/SwiftCallingConv.h`
Purpose: Swift ABI lowering support declarations shared by Clang codegen. Important symbols: `swiftcall::SwiftAggLowering` for decomposing aggregates, legality/passing classification helpers, `classifyReturnType`, `classifyArgumentType`, `computeABIInfo`, and `isSwiftErrorLoweredInRegister`. Dependencies: Clang AST records/types/layout, `ABIArgInfo`, `CGFunctionInfo`, LLVM IR type classes. Integration role: target- and ABI-aware classification layer parallel to standard C/C++ ABI handling, reused when Clang must honor Swift calling conventions. Risks/study notes: aggregate lowering tracks byte ranges and legalized component types; correctness hinges on precise layout/alignment handling, especially for vectors, bitfields, and mandatory indirect record cases.
