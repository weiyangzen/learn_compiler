# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/bitwise-pointer-cast.cpp

## Purpose
Tests `bugprone-bitwise-pointer-cast` for pre-C++20 pointer-to-pointer casts performed via `memcpy`.

## Important APIs/Data Structures
Mocks global `memcpy` and `std::memcpy`, then copies between pointer objects and between integer/pointer objects. Representative declarations: `void memcpy(void* to, void* dst, unsigned long long size)`; `namespace std`; `using ::memcpy;`; `void pointer2pointer()`; `int x{};`.

## Control Flow
Pointer-to-pointer `memcpy` calls warn, non-pointer value copies do not, and pointer-integer transfers are explicitly allowed by this checker. The source has 41 lines, 2 CHECK directives, and 2 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained `%check_clang_tidy` test. RUN lines: `RUN: %check_clang_tidy %s bugprone-bitwise-pointer-cast %t`

## Integration Points
Validates detection of type-punning pointer casts through byte-copy APIs. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
The checker needs type information for the pointed-to destination/source objects, not just the call name. Integer-pointer exceptions must stay narrow.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 2 total CHECK lines.
