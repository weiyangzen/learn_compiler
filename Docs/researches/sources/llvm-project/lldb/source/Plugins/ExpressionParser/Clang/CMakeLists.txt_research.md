# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/CMakeLists.txt

## Purpose
This CMake file declares the `lldbPluginExpressionParserClang` library and the full set of Clang expression-parser implementation sources.

## Important APIs and Data Structures
The central API is `add_lldb_library(lldbPluginExpressionParserClang ...)`. It lists AST utilities, parser components, expression variable support, IR transforms, module handlers, function callers, and utility functions. It depends on `intrinsics_gen`, LLVM components `Core`, `ExecutionEngine`, `ipo`, `MCJIT`, `Support`, and `TargetParser`, LLDB libraries including core/expression/host/interpreter/symbol/target/utility/value-object/language/runtime/type-system plugins, and Clang libraries such as AST, CodeGen, Frontend, Lex, Parse, Rewrite, Sema, and Serialization.

## Control flow
CMake compiles all listed Clang expression parser sources into one LLDB library target, ensures generated intrinsics are available, and links against LLVM/Clang/LLDB dependencies required by parsing, codegen, JIT, and type-system integration.

## Dependencies
Dependencies span LLVM JIT/codegen infrastructure, Clang frontend and semantic libraries, LLDB expression and target libraries, C++ language support, Objective-C runtime support, and the Clang type-system plugin.

## Integration points
This target is the build integration point for LLDB's Clang-backed expression evaluation. The source list includes files beyond this work item, so this report notes the target-level role without researching those unlisted files.

## Risks
The file is dependency-sensitive: missing a Clang library or LLVM component can produce link failures, while omitting a source removes parser behavior. Because the target aggregates many components, unrelated source changes can expose dependency gaps here.

## Test/build signals
Signals include successful build and link of `lldbPluginExpressionParserClang`, generated intrinsics availability, and expression evaluation tests covering Clang parsing, code generation, JIT execution, modules, and language/runtime integration.
