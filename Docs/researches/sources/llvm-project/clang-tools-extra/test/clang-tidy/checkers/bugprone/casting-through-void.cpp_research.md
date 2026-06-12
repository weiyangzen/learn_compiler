# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/casting-through-void.cpp

## Purpose
This C++ regression test verifies that `bugprone-casting-through-void` warns when a pointer is converted through `void *` or `const void *` before becoming another object pointer type.

## Important APIs/Data Structures
Aliases `V` and `CV` model typedef spelling in diagnostics. Globals of `int`, `double`, and const variants drive source and destination type combinations. Functions cover `static_cast`, `reinterpret_cast`, C-style casts, functional casts through alias `I`, `__builtin_bit_cast`, and a const-cast regression namespace.

## Control Flow
Each function groups related cast syntax. Positive examples expect warnings; direct casts to `void *` or back to `void *` are no-warning controls.

## Dependencies
The file is standalone C++ and depends on `%check_clang_tidy`.

## Integration Points
It probes cast-expression matching, typedef-preserving diagnostic text, const qualification, functional cast handling, builtin bit-cast support, and a regression where `const_cast<void *>` should not crash or warn incorrectly.

## Risks
Type spelling and source range changes affect diagnostics. Over-broad matching could warn on harmless `void *` identity casts.

## Test/Build Signals
The `RUN` line runs `%check_clang_tidy %s bugprone-casting-through-void %t`; `CHECK-MESSAGES` lines require the "use reinterpret_cast instead" diagnostic at the outer cast.
