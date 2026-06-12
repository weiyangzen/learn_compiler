# Research: sources/llvm-project/lldb/tools/lldb-rpc-gen/RPCCommon.cpp

## Purpose
This file implements shared type, method, naming, and filtering logic used by LLDB RPC code generators.

## Important APIs/Data Structures
Key data includes `DisallowedClasses`, `DisallowedMethods`, constructor/copy-operation exception lists, `MethodsWithPointerPlusLen`, and `ClassesThatInheritFromObjectRef`. Key APIs include type classifiers, mangled-name generation, namespace replacement, `Method` construction, parameter-list rendering, and connection-parameter inference.

## Control Flow
The generator asks these helpers whether types and methods are allowed, extracts stable mangled names from Clang AST declarations, builds `Method` objects from `CXXMethodDecl`s, detects default arguments and pointer-plus-length pairs, and emits method parameter strings for server or library generation.

## Dependencies
It depends on Clang AST, mangle context, lexer source extraction, attributes, and LLVM string/container utilities.

## Integration Points
`lldb-rpc-gen.cpp`, `RPCServerHeaderEmitter`, and `RPCServerSourceEmitter` rely on this file to make consistent support and emission decisions.

## Risks
Several policies are encoded as hard-coded mangled names, which are stable only if the SB API ABI remains as expected. Pointer-plus-length detection is a heuristic backed by a list rather than annotations.

## Test/Build Signals
Signals include generator unit/shell tests, successful generation from SB headers, and compilation of generated RPC sources.
