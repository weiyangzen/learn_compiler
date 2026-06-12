# Research: sources/llvm-project/flang/include/flang/Frontend/CompilerInstance.h

## Purpose
`CompilerInstance` is the top-level owner and coordinator for a single Flang frontend compilation. It holds invocation options, source management, parser state, semantic state, diagnostics, output files, target machine, pass plugins, and timing streams.

## Important APIs/Data Structures
Important members include `CompilerInvocation`, `AllSources`, `AllCookedSources`, `Parsing`, `Semantics`, `SemanticsContext`, `RuntimeDerivedTypeTables`, `TargetMachine`, diagnostics engine, output file tracking, pass plugin list, and MLIR/LLVM timing managers. Public APIs expose option forwarding, diagnostics creation, semantic context creation, target setup, output file creation, action execution, and timing stream access.

## Control Flow
Clients set an invocation, create diagnostics, set up target state, then execute a `FrontendAction` through `executeAction()`. Actions obtain parser/semantic/output/target services from the instance. Output files are tracked so they can be erased on failure. Timing streams are initialized and consumed around action execution when timing is enabled.

## Dependencies
The header depends on frontend invocation/action/parser/preprocessor headers, semantic runtime type info and semantics, support string streams, LLVM pass plugins, raw streams, and target machines. It also exposes Clang diagnostic engine types.

## Integration Points
`FrontendTool::executeCompilerInvocation` drives this class. `FrontendAction` subclasses call into it for current input processing, diagnostics, parse/sema state, output files, target features, and plugin lists. `CompilerInvocation::getSemanticsCtx()` is used to create semantic context based on options.

## Risks
Many getters assert that required state is initialized; incorrect lifecycle ordering causes hard failures. Output stream ownership is split between default output files and user-provided streams. Target machine and timing streams must be configured before use. Existing output files may be erased if action failure handling is wrong.

## Test/Build Signals
Frontend action tests should cover diagnostics creation, output file cleanup on errors, target-machine setup, timing enablement, plugin loading, and action execution over multiple inputs. Build failures often signal dependency or ownership type drift with LLVM/Clang APIs.
