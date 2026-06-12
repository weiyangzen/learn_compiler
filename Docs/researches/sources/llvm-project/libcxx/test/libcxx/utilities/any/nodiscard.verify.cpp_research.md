# Research: sources/llvm-project/libcxx/test/libcxx/utilities/any/nodiscard.verify.cpp

## Purpose
Checks `std::any` observers, factories, and casts are annotated `[[nodiscard]]`.

## Important APIs/Data Structures
`std::any`, `has_value`, `type`, `make_any`, `any_cast`, `std::as_const`, and vector construction.

## Control Flow
The test constructs an `any`, discards results from observers and casts, and expects warnings. RTTI-dependent `type()` coverage is skipped when RTTI is disabled.

## Dependencies
Includes `<any>`, `<utility>`, `<vector>`, and `test_macros.h`; requires C++17 or newer.

## Integration Points
Guards user-facing API annotations for `any` value access and construction helpers.

## Risks
RTTI configuration changes coverage. Diagnostic expectations are compiler-specific.

## Test/Build Signals
Passing means ignored `any` results produce expected nodiscard warnings.
