# Research: sources/llvm-project/flang/tools/fir-lsp-server/fir-lsp-server.cpp

## Purpose
Defines the FIR language-server executable entry point by initializing FIR dialect support and delegating to MLIR's LSP server main.

## Important APIs/Data Structures
The only public control point is `main(int, char**)`, which uses `fir::support::registerDialects` through `MlirLspServerMain`.

## Control Flow
Startup constructs the dialect registry via Flang FIR initialization, then MLIR's LSP implementation handles command-line parsing, JSON-RPC, document management, and diagnostics.

## Dependencies
Depends on `mlir/Tools/mlir-lsp-server/MlirLspServerMain.h` and `flang/Optimizer/Support/InitFIR.h`.

## Integration Points
Integrated as the `fir-lsp-server` tool, linked with FIR/HLFIR/CUF/MIF dialects and MLIR LSP support by its CMake file.

## Risks
Risks are missing dialect registration, causing FIR documents to parse poorly in the LSP, and dependency drift from MLIR LSP APIs.

## Test/Build Signals
Build signal is the `fir-lsp-server` target linking. Test signal is smoke-starting the server or opening FIR/MLIR documents without unknown-dialect failures.
