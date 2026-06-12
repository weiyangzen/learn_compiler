# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-smartptr-get.cpp

## Purpose
Main suite for `readability-redundant-smartptr-get`, detecting unnecessary `.get()` calls on smart pointers in contexts where the smart pointer itself can be used.

## Important APIs/Data Structures
Includes `<vector>`, `<memory>`, and `<cstddef>`, defines helper structs and pointer-like types, templates, member smart pointers, arrays, macros, and negative overloaded-get cases.

## Control Flow
Positive cases cover dereference, member access, comparison, boolean checks, return/call contexts, templates, and member access through smart pointers. Negative cases include raw pointer requirements and custom types with nonstandard `get()` behavior.

## Dependencies
Depends on standard smart pointer types, clang semantic analysis, overload handling, templates, and source rewrite of member-call expressions.

## Integration Points
Primary regression file for smart pointer cleanup in the readability module, with macro and MSVC-specific companions.

## Risks
`.get()` is sometimes required to pass a raw pointer. Removing it incorrectly can change overload resolution or call a different operator. Custom `get()` methods are especially risky.

## Test/Build Signals
Passing requires 53 diagnostics and 32 fix checks.
