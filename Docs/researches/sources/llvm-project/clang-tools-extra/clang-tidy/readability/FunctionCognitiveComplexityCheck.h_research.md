# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/FunctionCognitiveComplexityCheck.h

## Purpose
Declares the clang-tidy check class that flags functions and lambdas whose cognitive complexity exceeds a configured threshold.

## Important APIs/Data Structures
`FunctionCognitiveComplexityCheck` derives from `ClangTidyCheck`. It stores `Threshold`, `DescribeBasicIncrements`, and `IgnoreMacros`, and overrides option storage, matcher registration, and checking. The traversal kind is source-spelled only.

## Control Flow
Construction reads options. Clang-tidy invokes `registerMatchers` for functions and lambdas, then `check` delegates metric computation to the implementation visitor.

## Dependencies
Depends on `../ClangTidyCheck.h` and Clang matcher result types through the base interface.

## Integration Points
Implemented in the matching `.cpp` and used by the readability module under the documented `function-cognitive-complexity` check name.

## Risks
Changing option types or defaults can affect many diagnostics. Since implementation details live outside the header, any new metric knob must be reflected in both constructor and `storeOptions`.

## Test/Build Signals
Build verifies virtual overrides. Tests should cover default threshold, option serialization, and source-spelled traversal behavior.
