# Research: sources/llvm-project/clang-tools-extra/modularize/PreprocessorTracker.h

## Purpose
Declares the modularize preprocessor tracking interface used to detect header behavior that changes across include paths. It abstracts callback registration, include-block validation, and final mismatch reporting for macro expansions and conditional directives.

## Important APIs/Data Structures
`Modularize::PreprocessorTracker` exposes `handlePreprocessorEntry`, `handlePreprocessorExit`, `handleIncludeDirective`, `checkForIncludesInBlock`, `reportInconsistentMacros`, `reportInconsistentConditionals`, and static `create`. The class is purely virtual except for the destructor and factory.

## Control Flow
Callers create one tracker, enter each preprocessing session after constructing a `clang::Preprocessor`, let registered `PPCallbacks` collect observations, notify exit after preprocessing, and finally ask the tracker to report macro and conditional inconsistencies.

## Dependencies
Depends on `clang/Lex/Preprocessor.h`, LLVM `StringRef`, `SmallVector`, and `raw_ostream` types made available through the included Clang header graph.

## Integration Points
Integrated by modularize AST action/consumer code that owns the tracker while compiling many headers. The block-check methods are intended for AST visitors that inspect `extern` and `namespace` source ranges.

## Risks
The interface assumes source ranges remain meaningful while the preprocessor/source manager are alive. Implementations must preserve enough formatted source text before reporting time because the per-compilation `SourceManager` will be gone.

## Test/Build Signals
Build coverage comes from modularize linking against this header and lit tests that exercise modularize preprocessor diagnostics.
