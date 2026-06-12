# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-format-macro.cpp

## Purpose
This test verifies `modernize-use-std-format` fixes calls that are wrapped as macro arguments.

## Important APIs/Data Structures
`String::Printf` is the configured format-like function, `WRAP_MSG` is a pass-through macro, and the replacement is `fmt::format`.

## Control Flow
The check runs in C++20-or-later mode with custom function and header options. The call inside `WRAP_MSG(...)` should be rewritten while preserving the macro wrapper.

## Dependencies
It depends on `<string>`, macro argument source ranges, format conversion, and `<fmt/format.h>` header insertion.

## Integration Points
The test targets safe rewriting when the call expression is inside a macro argument but the format string is still directly visible.

## Risks
Macro wrapping can make replacement ranges invalid or cause the fixer to remove the wrapper. Header insertion must still occur.

## Test/Build Signals
Passing requires `#include <fmt/format.h>` and `return WRAP_MSG(fmt::format("value {}", n));`.
