# Research: sources/llvm-project/flang/include/flang/Frontend/CompilerInvocation.h

## Purpose
This header defines the configuration object produced from frontend command-line arguments. `CompilerInvocation` aggregates diagnostic, preprocessing, frontend, parser, lowering, target, codegen, language, and semantic options.

## Important APIs/Data Structures
`CompilerInvocationBase` stores shared diagnostic and preprocessor options. `CompilerInvocation` stores `FrontendOptions`, parser `Options`, `LoweringOptions`, `TargetOptions`, `CodeGenOptions`, `LangOptions`, module output settings, semantic warning/error controls, default kinds, analyzed-object unparsing callbacks, compiler invocation text, and timer enablement.

## Control Flow
`createFromArgs()` parses command-line arguments into the option aggregates. Follow-up methods derive parser, semantic, lowering, macro, and predefinition state from the parsed frontend/preprocessor options. `getSemanticsCtx()` creates a configured semantic context for cooked sources and a target machine.

## Dependencies
The header depends on Flang frontend option headers, lowering options, parser options, semantics, language options, MLIR timing, Clang diagnostics, and LLVM option argument lists. It references LLVM `TargetMachine`.

## Integration Points
`CompilerInstance` owns and forwards this object. Parser actions, semantic checks, lowering bridge creation, target setup, and code generation all draw configuration from it. The analyzed-object unparsing callbacks bridge evaluate objects back into parser unparsing.

## Risks
Several TODO comments identify duplicated option state between frontend, parser, and semantic options. Incorrect synchronization among `setDefaultFortranOpts()`, `setFortranOpts()`, and semantic setup can cause command-line behavior drift. `argv0` is a raw pointer and must outlive use.

## Test/Build Signals
Driver parsing tests should cover modules, warning/error settings, macro collection, language defaults, lowering options derived from optimization level, and timer flags. Build signals include compatibility with Clang diagnostic and LLVM option APIs.
