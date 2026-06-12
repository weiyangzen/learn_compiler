# Research: sources/llvm-project/flang/include/flang/Frontend/FrontendAction.h

## Purpose
This header defines the abstract action lifecycle for Flang frontend operations. A `FrontendAction` represents one operation over one input, such as parsing, semantic analysis, debug dumping, or code generation.

## Important APIs/Data Structures
`FrontendAction` stores the current `FrontendInputFile` and a `CompilerInstance*`. Subclasses implement `executeAction()` and can override `beginSourceFileAction()` and `shouldEraseOutputFiles()`. Public methods include `beginSourceFile()`, `execute()`, `endSourceFile()`, `setCurrentInput()`, and accessors for the current file/buffer name.

## Control Flow
The driver calls `beginSourceFile()` to bind the instance and input and run subclass initialization. `execute()` invokes the protected virtual action. `endSourceFile()` performs post-processing and output cleanup. Helper methods run prescan, parse, semantic checks, runtime type table generation, and fatal diagnostic reporting.

## Dependencies
The header depends on `FrontendOptions.h` for input file state and LLVM `Error` for action execution status. It forward-declares `CompilerInstance`.

## Integration Points
`CompilerInstance::executeAction()` drives actions through this API. `FrontendActions.h` provides concrete subclasses. Parser, semantics, and codegen helpers are reached through protected lifecycle helpers and the bound compiler instance.

## Risks
Subclasses must respect lifecycle ordering: `instance` and `currentInput` are only valid after `beginSourceFile()`. Fatal prescan/parse/sema errors must be reported consistently or outputs may survive failed compilations. The typo-like parameter name `currentIntput` is harmless but easy to copy.

## Test/Build Signals
Tests should exercise action success and failure paths, output erasure decisions, current-file access for file and buffer inputs, and fatal diagnostic reporting. Build signals include subclass override compatibility.
