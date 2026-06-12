# Research: sources/llvm-project/flang/include/flang/Frontend/FrontendOptions.h

## Purpose
This header defines frontend-level option types for selecting actions, identifying input language/form, representing input files or buffers, and storing user-visible frontend settings.

## Important APIs/Data Structures
`ActionKind` enumerates frontend operations from syntax-only parsing to code emission and debug dumps. Suffix helpers classify fixed/free form, preprocessing, and CUDA Fortran files. `Language`, `FortranForm`, `InputKind`, and `FrontendInputFile` model input type and source origin. `FrontendOptions` stores flags, input list, output file, action, source form, environment defaults, fixed-form columns, feature controls, encoding, plugins, and forwarded LLVM/MLIR arguments.

## Control Flow
`FrontendInputFile` constructors derive fixed/free form, preprocessing, and CUDA status from file suffixes for file inputs; buffer inputs carry only their kind. `FrontendOptions::getInputKindForExtension()` maps file extensions to input language. Driver parsing fills the struct, and frontend execution reads it to choose actions and configure parser behavior.

## Dependencies
The header depends on lowering environment defaults, parser character encoding and unparsing support, language feature controls, LLVM string refs and memory buffers, and STL strings/vectors.

## Integration Points
`CompilerInvocation` owns `FrontendOptions`; `CompilerInstance` and actions consume it for input iteration, output naming, source form, feature flags, plugins, and action selection. Preprocessor and parser setup use `mustBePreprocessed`, encoding, fixed-form columns, and feature controls.

## Risks
Suffix-derived behavior must match driver expectations, especially for preprocessing and CUDA Fortran. The `FortranForm` comments appear swapped relative to enum names, so consumers should rely on implementation behavior rather than comments alone. Buffer inputs do not receive suffix-derived form/preprocessing flags.

## Test/Build Signals
Tests should cover extension classification, `-x` input kinds, stdin/buffer behavior, plugin action fields, fixed/free form overrides, feature controls, and CUDA suffix detection.
