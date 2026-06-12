# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidy.h

## Purpose
`ClangTidy.h` declares the public framework entry points for running clang-tidy checks, discovering enabled checks/options, applying or exporting fixes, and constructing AST consumers.

## Important APIs/Data Structures
Key declarations are `ClangTidyASTConsumerFactory`, `getCheckNames()`, `ChecksAndOptions`, `getAllChecksAndOptions()`, `getCheckOptions()`, `filterCheckOptions()`, `runClangTidy()`, `FixBehaviour`, `handleErrors()`, `exportReplacements()`, and the `custom::RegisterCustomChecks` function pointer when custom checks are enabled. The factory owns `ClangTidyCheckFactories` and an optional overlay filesystem.

## Control Flow
Callers configure a `ClangTidyContext`, create a factory or call `runClangTidy()`, then use returned `ClangTidyError` records with `handleErrors()` or `exportReplacements()`. Discovery helpers create temporary contexts and factories to enumerate checks or collect default check options.

## Dependencies
The header depends on `ClangTidyDiagnosticConsumer.h`, `ClangTidyOptions.h`, LLVM string sets/VFS references, Clang Tooling compilation databases, and forward declarations for compiler/frontend types.

## Integration Points
This is the principal include for the clang-tidy executable and tools embedding clang-tidy. It ties command-line options, compilation databases, module registration, diagnostics, and replacement export into one API surface.

## Risks
The header exposes high-level APIs but relies on context lifetime and diagnostic-engine setup performed by implementation code. `filterCheckOptions()` assumes enabled checks are sorted. `custom::RegisterCustomChecks` is an externally assigned function pointer and must be coordinated with build-time feature support.

## Test/Build Signals
Compilation of clients including this header validates declarations. Functional signals are successful check enumeration, nonempty `ClangTidyError` vectors from `runClangTidy()`, applied fixes through `handleErrors()`, and YAML from `exportReplacements()`.

