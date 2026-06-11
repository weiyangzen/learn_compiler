# Research: sources/llvm-project/clang/lib/AST/ByteCode/Function.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Function.h`
Purpose: Declares bytecode functions and lexical/local scope metadata.

Important symbols/configuration: `Scope` stores per-block `Local` descriptors used for cleanup; `FunctionDeclTy` is `FunctionDecl*` or `BlockExpr*`; `Function::ParamDescriptor` carries descriptor, stack offset, frame offset, and `PrimType`. `Function` stores frame size, argument size, bytecode buffer, source map, scopes, params, and many semantic flags (`HasThisPointer`, `HasRVO`, `HasBody`, `Defined`, `Variadic`, `Virtual`, `Immediate`, `Constexpr`). Calling convention is documented explicitly: optional RVO pointer, optional `this`, then written params.

Dependencies: Uses `Descriptor`, `Source`, Clang AST decls/attrs, and LLVM containers.

Integration role: Central compiled artifact produced by bytecode emission and consumed by interpreter execution, debug dumping, and context caching.

Risks: The distinction between written parameters and full call-time parameters is subtle and affects stack layout everywhere. Comments note `ParamDescriptors` include both RVO and instance pointer conceptually, but storage here only holds written params plus flags, so callers must reconstruct full convention carefully.

Study notes: The documented calling convention in this header is one of the best entry points for understanding frame layout across the subsystem.
