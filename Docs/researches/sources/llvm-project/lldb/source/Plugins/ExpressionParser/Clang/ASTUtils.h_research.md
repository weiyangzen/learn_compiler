# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ASTUtils.h

## Purpose
`ASTUtils.h` declares adapter utilities for LLDB's Clang expression parser. It wraps external AST sources as semantic sources, forwards AST consumer callbacks, and multiplexes multiple external semantic sources with priority.

## Important APIs and Data Structures
`ExternalASTSourceWrapper` forwards `ExternalSemaSource` requests to an owned `ExternalASTSource` and filters undefined-but-used function declarations. `ASTConsumerForwarder` wraps an `ASTConsumer` as a `SemaConsumer`, forwarding all AST events and Sema hooks when available. `SemaSourceWithPriorities` owns ordered external sources and implements lookup/completion by trying higher-quality sources before lower-priority fallbacks.

## Control flow
Most methods are direct forwarding. Priority-source methods either return the first successful answer, aggregate side-effect-only notifications across all sources, or stop after a source completes a type/lookup. The intended priority model is that C++ modules answer first and debug info acts as fallback.

## Dependencies
The header depends on Clang `ExternalASTSource`, `ExternalSemaSource`, `Sema`, lookup structures, AST source descriptors, and LLVM intrusive reference-counting/casting utilities.

## Integration points
These wrappers are used when constructing expression parser AST contexts and Sema sources. They connect Clang modules, debug information, AST consumers, and LLDB-specific external source behavior.

## Risks
Priority semantics are subtle: some operations return first result, some merge, and some stop after completion. Incorrect routing can hide debug-info declarations behind module declarations or duplicate side effects. `ReadUndefinedButUsed()` intentionally removes functions because LLDB resolves function calls through symbols/JIT linkage rather than requiring definitions.

## Test/build signals
Signals include successful expression parsing with both C++ modules and debug info, type completion fallback behavior, typo/lookup tests, and absence of undefined-function diagnostics for JIT-called functions.
