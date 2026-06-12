# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/UseNewMLIROpBuilderCheck.cpp

## Purpose
Implements a transformer-based check that migrates MLIR `builder.create<OpType>(...)` calls to the newer `OpType::create(builder, ...)` spelling.

## Important APIs/Data Structures
Important APIs are the custom `rewrite` `EditGenerator`, `useNewMlirOpBuilderCheckRule`, transformer range selectors, stencils, and the `UseNewMlirOpBuilderCheck` constructor that passes the rule to `TransformerClangTidyCheck`.

## Control Flow
The rewrite generator evaluates the call and builder source ranges, emits warning-only edits for macro expansions, scans tokens to find `<OpType>` and argument delimiters, detects whether arguments exist, dereferences pointer builders when needed, and replaces the beginning of the old call with `OpType::create(builder...`. The rule matches `create` member calls on `mlir::OpBuilder` or pointers to it, prefers rewrites for non-temporary builders, and otherwise emits a no-op diagnostic.

## Dependencies
Depends on clang-tidy transformer utilities, Clang AST matchers, lexer utilities, `RangeSelector`, `RewriteRule`, `Stencil`, and LLVM error/format support.

## Integration Points
Registered as `llvm-use-new-mlir-op-builder`. It integrates through `utils::TransformerClangTidyCheck`, unlike most LLVM checks that implement `registerMatchers` directly.

## Risks
Token scanning assumes the call syntax contains findable `<`, `>`, and `(` tokens and returns errors otherwise. Macro calls warn without fix-its. Temporary builders are diagnosed but not rewritten.

## Test/Build Signals
Build signal requires `clangTransformer` linkage in the LLVM CMake target. Tests should cover value builders, pointer builders, implicit `this`, existing arguments, no arguments, comments between tokens, macros, and temporary builder expressions.
