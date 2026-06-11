# Research: sources/llvm-project/clang/lib/CodeGen/ABIInfo.h

Source group: `group-004870-f1a4ba5c6b3f`
Grouped report: `Docs/researches/groups/group-004870-f1a4ba5c6b3f_research.md`

## `sources/llvm-project/clang/lib/CodeGen/ABIInfo.h`
- Purpose: declares the abstract ABI policy interfaces used by Clang CodeGen.
- Important symbols: `ABIInfo` virtual hooks for `computeInfo`, `EmitVAArg`, homogeneous-aggregate checks, indirect passing helpers, mangling helpers, coercion hooks, and Arm64EC vararg classification; `SwiftABIInfo` for Swift calling convention decisions.
- Dependencies: Clang AST/type/attr APIs and LLVM calling-convention/type declarations.
- Integration role: target ABI implementations derive from these classes to classify function arguments/returns and to control ABI-sensitive lowering decisions throughout CodeGen.
- Risks: the interface exposes many optional hooks with conservative defaults, so behavior can silently fall back to generic handling unless a target overrides it.
- Study notes: `RuntimeCC` and the indirect-passing helpers are useful orientation points when tracing how target ABIs influence function signatures and varargs lowering.
