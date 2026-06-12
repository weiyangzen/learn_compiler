# Research: sources/llvm-project/flang/lib/Frontend/CompilerInstance.cpp

## Purpose

`CompilerInstance.cpp` implements the frontend instance that owns invocation state, source managers, parsing state, diagnostics, output files, timers, target feature synthesis, and LLVM `TargetMachine` setup. It coordinates execution of frontend actions over input files.

## Important APIs and Data Structures

- `CompilerInstance` owns `CompilerInvocation`, `AllSources`, `AllCookedSources`, `Parsing`, diagnostics, output stream state, tracked output files, timing streams, timing manager, and target machine.
- Output helpers include `getOutputFilePath()`, `createDefaultOutputFile()`, `createOutputFileImpl()`, and `clearOutputFiles()`.
- Action/diagnostic APIs include `executeAction()`, `createDiagnostics()`, and static `createDiagnostics(...)`.
- Target feature helpers include `getExplicitAndImplicitAMDGPUTargetFeatures()`, `getExplicitAndImplicitNVPTXTargetFeatures()`, `getExplicitAndImplicitPPCTargetFeatures()`, and `CompilerInstance::getTargetFeatures()`.
- `CompilerInstance::setUpTargetMachine()` creates and configures the LLVM target machine from target and codegen options.

## Control Flow

Construction creates default invocation and parser/source objects and sets source encoding to UTF-8. `executeAction()` applies invocation defaults, updates Fortran options from user input, sets source encoding, creates the target machine, configures lowering options, optionally enables timing, and then runs the supplied `FrontendAction` once per configured input file through `beginSourceFile()`, `execute()`, and `endSourceFile()`. It prints timing streams after action execution and returns success only when diagnostics report no errors.

Output file creation derives the path from `-o`, input basename plus extension, or `-` for stdin/stdout-like flows. It creates an `llvm::raw_fd_ostream`, wraps non-seekable binary streams in `llvm::buffer_unique_ostream` for `pwrite` support, tracks successful outputs, reports diagnostics on failure, and can remove tracked outputs during cleanup.

Target setup looks up the LLVM target from the triple, converts optimization level and code model options, synthesizes target features, fills LLVM `TargetOptions`, and calls `createTargetMachine()`. AMDGPU, NVPTX, and PPC targets add implicit features not present in the raw command-line feature list; other targets join user-written features directly.

## Dependencies

This file depends on Flang frontend invocation/options/actions/diagnostics, parser source/provenance/parsing classes, semantic feature controls, Flang timing support, MLIR timing output helpers, Clang diagnostics, LLVM target registry, target parser helpers for AMDGPU/PPC/triples, LLVM filesystem/path/raw stream utilities, and LLVM pass timing globals.

## Integration Points

`CompilerInstance` is the execution context passed to frontend actions. It bridges driver-parsed `CompilerInvocation` data to parser setup, semantic/lowering options, diagnostics, generated output streams, MLIR/LLVM timing, target feature strings, and LLVM code generation. `CodeGenOptions.cpp` supplies code model parsing used by `setUpTargetMachine()`.

## Risks

The destructor asserts that output files are cleared, so action paths must finalize or clear tracked outputs. `executeAction()` consumes action errors without directly turning them into diagnostics unless the action reported them. Timing output lifetime is handled carefully by redirecting the timing manager to a null stream before owned streams are destroyed. Target feature synthesis is target-specific and must preserve user feature overrides while adding implicit GPU/PPC features. Binary non-seekable outputs need buffering for object emission.

## Test and Build Signals

Build signals are successful compilation/linking of `flangFrontend` with LLVM target components. Behavioral signals include correct frontend action execution over multiple inputs, diagnostic client setup, output path derivation for `-o`, stdin, and extension replacement, cleanup of failed outputs, timing output with `-ftime-report`-style options, target machine creation for normal and GPU/PPC triples, feature-string ordering, and correct large-data threshold handling for x86-64 medium/large code models.
