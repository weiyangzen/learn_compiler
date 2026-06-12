# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-function-ptr-dereference.cpp

## Purpose
Tests `readability-redundant-function-ptr-dereference`, which removes unnecessary `*` before function pointer calls.

## Important APIs/Data Structures
Uses function declarations, function pointer variables, templates invoking callable parameters, overloaded target signatures, and negative cases where dereference is not redundant or cannot be rewritten safely.

## Control Flow
Positive examples call `(*fp)(...)` where `fp(...)` is equivalent and expect diagnostics/fixes. Template instantiations ensure the check handles dependent call sites after instantiation.

## Dependencies
Depends on clang call expression analysis, function pointer type recognition, template instantiation, and source replacement around parentheses and unary `*`.

## Integration Points
Provides focused regression coverage for a small source-cleanup check in the readability module.

## Risks
Function pointers, callable objects, and overloaded operators can look similar. Removing dereference from the wrong expression could alter overload resolution or parse structure.

## Test/Build Signals
Passing requires the default `%check_clang_tidy` run to match all redundant dereference diagnostics and fixes.
