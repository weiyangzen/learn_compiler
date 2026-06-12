# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/AvoidEndlCheck.h

## Purpose
Declares the C++ `AvoidEndlCheck` performance check.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, has an inline constructor, and overrides language support, matcher registration, diagnostics, and traversal kind.

## Control Flow
Callback flow is implemented in the `.cpp`, with this header enabling C++-only execution.

## Dependencies
Depends on `ClangTidyCheck`.

## Integration Points
Integrated in the performance module under the avoid-endl check name.

## Risks
The traversal kind avoids diagnostics from implicit AST nodes, which matters for stream operator expressions.

## Test/Build Signals
Build/test signals include C++ language gating and traversal behavior.
