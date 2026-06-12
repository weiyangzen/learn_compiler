# Research: sources/llvm-project/flang/lib/Frontend/FrontendOptions.cpp

## Purpose
This file implements suffix classification for Flang frontend inputs. It identifies fixed-form Fortran, free-form Fortran, files that should be preprocessed by default, CUDA Fortran suffixes, and maps file extensions to `InputKind` languages.

## Important APIs/Data Structures
The exported helpers are `isFixedFormSuffix()`, `isFreeFormSuffix()`, `isToBePreprocessed()`, `isCUDAFortranSuffix()`, and `FrontendOptions::getInputKindForExtension()`. They return booleans or `InputKind` values using the `Language` enum for Fortran, LLVM IR, MLIR, or unknown input.

## Control Flow
Suffix checks are simple string membership tests. Fixed-form suffixes include traditional fixed-form and uppercase/preprocessed variants such as `f`, `F`, `for`, `FOR`, `fpp`, and `FPP`. Free-form suffixes include modern Fortran suffixes, uppercase preprocessed variants, and CUDA Fortran `cuf`/`CUF`. Preprocessing defaults are uppercase or explicitly preprocessed suffixes. `getInputKindForExtension()` first recognizes Fortran suffixes, then LLVM IR/bitcode suffixes, then FIR/MLIR suffixes, otherwise returns unknown.

## Dependencies
The implementation depends only on `FrontendOptions.h` and LLVM `StringRef` through that header. A comment notes that the suffix lists must stay synchronized with `flang/test/lit.cfg.py`.

## Integration Points
`CompilerInvocation::parseFrontendArgs()` uses this mapping when `-x` does not provide an input kind. `FrontendInputFile` behavior depends on the same suffix classification for fixed/free form, preprocessing, and CUDA Fortran decisions used in `FrontendAction::beginSourceFile()`.

## Risks
Suffix lists are duplicated with test configuration, so adding a supported extension in one place without the other creates test and driver drift. Uppercase suffixes have semantic meaning for default preprocessing, so case changes can alter macro behavior. Unknown extensions are still accepted as unknown input kind, and later action validation must reject inappropriate inputs.

## Test/Build Signals
Tests should cover each suffix category, uppercase preprocessing behavior, CUDA Fortran detection, LLVM IR and MLIR extensions, unknown extensions, and `-x` overriding extension-derived kind. Build signals are minimal, mostly header/API compatibility and synchronization with lit configuration.
