# Research: sources/llvm-project/llvm/include/llvm/IR/GlobalIFunc.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/GlobalIFunc.h`
Purpose: declares `GlobalIFunc`, the IR representation of ELF indirect functions resolved at runtime by a resolver.

Important symbols/configuration: `GlobalIFunc` is a final `GlobalObject` with one operand: the resolver `Constant*`. Key APIs are `create()`, `getResolver()`, `setResolver()`, `getResolverFunction()` for peeling resolver expressions to a `Function`, and `applyAlongResolverPath()` to visit base objects and aliases along resolver-related indirection.

Dependencies/integration: ties into `Module`, `GlobalObject`, ELF ifunc semantics, and constant-expression/alias resolution.

Risks: the resolver may be wrapped in `ConstantExpr` or aliases, so direct resolver inspection is insufficient. Valid linkage set is narrower than general globals.

Study notes: `applyAlongResolverPath()` signals that resolver identity often requires chasing a chain, which matters for analyses and transformations touching ifuncs.
