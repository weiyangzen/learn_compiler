# Research: sources/llvm-project/lldb/tools/lldb-rpc-gen/lldb-rpc-gen.cpp

## Purpose
This is the main ClangTool executable that scans LLDB SB API headers and emits RPC server source/header files plus metadata definition files.

## Important APIs/Data Structures
Important structures are `GeneratedByproducts`, `SupportLevel`, `SBVisitor`, `SBConsumer`, `SBAction`, and `SBActionFactory`. Important functions include `CreateOutputFile`, `EmitAmalgamatedServerHeader`, `EmitClassNamesFile`, `EmitMethodNamesFile`, and `EmitSkippedMethodsFile`.

## Control Flow
`main` parses compile commands and `--output-dir`, creates output directories, emits an amalgamated server header, runs a ClangTool over headers, and writes class/method/skipped-method byproducts. `SBVisitor` skips disallowed records, evaluates method support, and invokes server source/header emitters for implemented public methods.

## Dependencies
It depends on Clang AST/tooling/frontend/PCH support, LLVM command-line/path/output utilities, and the shared RPC generator helpers.

## Integration Points
It is driven by `LLDBRPCGeneration.cmake` and generates files consumed by the lldb-rpc build and server implementation.

## Risks
Unsupported and unimplemented method policies directly affect RPC API coverage. Output paths and `ToolOutputFile::keep` behavior must be correct or generation can leave partial byproducts.

## Test/Build Signals
Signals are generator exit status, presence of `SBClasses.def`, `SBAPI.def`, `SkippedMethods.txt`, generated server headers/sources, and successful compilation of generated code.
