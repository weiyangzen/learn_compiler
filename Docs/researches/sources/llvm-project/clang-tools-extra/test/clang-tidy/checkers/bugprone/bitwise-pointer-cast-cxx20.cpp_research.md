# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/bitwise-pointer-cast-cxx20.cpp

## Purpose
Adds C++20 `std::bit_cast` coverage to `bugprone-bitwise-pointer-cast`.

## Important APIs/Data Structures
Mocks `memcpy`, `std::memcpy`, and a templated `std::bit_cast`, then uses pointer-to-pointer, value-to-value, pointer-integer, and integer-pointer conversions. Representative declarations: `void memcpy(void* to, void* dst, unsigned long long size)`; `namespace std`; `template <typename To, typename From>`; `using ::memcpy;`; `void pointer2pointer()`.

## Control Flow
The file warns on `std::bit_cast` between pointer types and on `memcpy` between pointer objects, while accepting value bit_cast and pointer-integer conversions. The source has 63 lines, 4 CHECK directives, and 4 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Runs `%check_clang_tidy` in C++20-or-later mode. RUN lines: `RUN: %check_clang_tidy -std=c++20-or-later %s bugprone-bitwise-pointer-cast %t`

## Integration Points
Updates pointer bitwise-cast diagnostics for modern C++ code using `std::bit_cast`. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Template aliases and pointer typedefs must still resolve to pointer-to-pointer casts. Over-broad matching could flag valid value bit casts.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 4 total CHECK lines.
