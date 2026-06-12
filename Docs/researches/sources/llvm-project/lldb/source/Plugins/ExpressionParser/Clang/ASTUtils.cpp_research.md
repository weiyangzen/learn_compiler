# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ASTUtils.cpp

## Purpose
`ASTUtils.cpp` provides out-of-line destructors and `PrintStats()` implementations for utility wrapper classes declared in `ASTUtils.h`.

## Important APIs and Data Structures
It defines `ExternalASTSourceWrapper::~ExternalASTSourceWrapper()`, `ExternalASTSourceWrapper::PrintStats()`, `ASTConsumerForwarder::~ASTConsumerForwarder()`, `ASTConsumerForwarder::PrintStats()`, `SemaSourceWithPriorities::~SemaSourceWithPriorities()`, and `SemaSourceWithPriorities::PrintStats()`.

## Control flow
Each `PrintStats()` call delegates to the wrapped source or consumer. `SemaSourceWithPriorities::PrintStats()` iterates all priority-ordered sources and forwards the call.

## Dependencies
The file depends only on the declarations in `ASTUtils.h` and the Clang virtual interfaces those declarations implement.

## Integration points
These definitions complete the vtables for AST utility wrappers used by the Clang expression parser's external-source and consumer pipeline.

## Risks
The behavior is thin delegation; the main risk is null wrapped pointers, which the constructors or users are expected to prevent.

## Test/build signals
Signals are successful linking of vtables and no crashes when Clang or LLDB requests AST/source statistics.
