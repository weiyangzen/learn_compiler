# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/non-const-parameter.cpp

## Purpose
Main test suite for `readability-non-const-parameter`, identifying pointer parameters whose pointees are not modified and can be `const`-qualified.

## Important APIs/Data Structures
Uses free functions, arrays, pointer aliases, member access, templates, overloaded operators, function pointers, pointer arithmetic, references, and negative mutation cases. The key data is pointee write analysis.

## Control Flow
Positive examples read through pointer parameters and expect warnings/fixes. Negative examples write through pointers, pass them to mutating callees, return mutable access, or involve semantic uncertainty.

## Dependencies
Depends on clang AST and semantic analysis for pointer use, aliasing, parameter declarations, and fix-it insertion. No external includes are needed.

## Integration Points
Acts as the primary regression fixture for const-parameter inference and its fix-it integration.

## Risks
The check can be unsound if it misses indirect writes or aliases. It can also be too conservative and miss useful const recommendations. Fix placement around typedefs and templates is sensitive.

## Test/Build Signals
Passing requires 28 expected diagnostics and 18 fix lines.
