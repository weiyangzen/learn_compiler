# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/IRForTarget.h

## Purpose

`IRForTarget.h` declares the IR transformer that prepares Clang expression LLVM IR for execution in the target process rather than in the host compiler context.

## Important APIs and Data Structures

- `IRForTarget` is constructed with a `ClangExpressionDeclMap`, variable-resolution flag, `IRExecutionUnit`, error stream, execution policy, and wrapper function name.
- `runOnModule(...)` runs the full transformation.
- `LookupResult` describes lookup outcomes for related resolution paths.
- `DeclForGlobal(...)` exposes Clang declaration lookup from LLVM global metadata.
- Private passes cover function linkage, result variable creation, Objective-C constant strings/selectors, persistent allocas, variables/symbols/classes, call resolution, guard removal, variable replacement, and constant unfolding.
- Member state tracks module/data layout, result name/type, target function name, runtime helper callees, pointer-sized integer type, and execution policy.

## Control flow

The transformer is configured once per expression module. `runOnModule` invokes the declared private passes in a fixed order so metadata is harvested before globals are erased and variable layout is complete before references are redirected through the argument struct.

## Dependencies

The header depends on LLVM pass/type declarations, LLDB `TaggedASTType`, `ConstString`, `Status`, streams, execution policy types, and forward declarations for Clang declarations and LLDB expression execution structures.

## Integration points

It sits between `ClangExpressionParser` IR generation and `IRExecutionUnit` JIT insertion. It consumes declaration-map metadata that was produced during parsing and produces IR compatible with materialization/dematerialization in the target.

## Risks

The pass ordering is semantically important; moving result/persistent/external rewrites can strand metadata or erase needed globals too early. The wrapper function name and argument naming must match `ClangExpressionSourceCode` and AST synthesis conventions.

## Test/Build Signals

Signals include module-pass compilation against current LLVM APIs, correct global metadata lookup by the IR interpreter, expression execution with and without variable resolution, and stable behavior for target-specific pointer signing fixups.
