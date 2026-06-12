# Research: sources/llvm-project/flang/include/flang/Frontend/PreprocessorOptions.h

## Purpose
This header defines the small option aggregate used to pass preprocessing-related command-line settings into Flang parser setup.

## Important APIs/Data Structures
`PPMacrosFlag` communicates whether predefined and command-line macros should be included, excluded, or inferred from the file extension. `PreprocessorOptions` stores macro definitions/undefinitions, `-I` directories, intrinsic module paths, line directive suppression, cooked stream formatting, include-line preprocessing, and macro dumping.

## Control Flow
Driver parsing populates `PreprocessorOptions`. `CompilerInvocation::collectMacroDefinitions()` and `setFortranOpts()` copy these options into parser options. `addMacroDef()` and `addMacroUndef()` append macro entries with an `isUndef` boolean.

## Dependencies
The header uses LLVM `StringRef` and STL vectors/strings/pairs. It has no parser dependency, which keeps preprocessing options lightweight.

## Integration Points
`CompilerInvocationBase` owns this struct, and `CompilerInstance::preprocessorOpts()` forwards it. Parser actions and prescanner formatting depend on its flags for `-E`, `-cpp/-nocpp`, `-P`, `-dM`, and include-line behavior.

## Risks
Macros are represented as strings plus an undef flag, so validation and parsing of macro syntax happen elsewhere. `macrosFlag` interacts with suffix-derived input behavior; mismatches can affect whether command-line macros are active.

## Test/Build Signals
Driver tests should cover macro definitions, undefinitions, include paths, intrinsic module paths, `-P`, `-dM`, `-fno-reformat`, include preprocessing, and extension-driven macro inclusion.
