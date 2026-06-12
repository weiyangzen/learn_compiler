# Research: sources/llvm-project/libcxx/include/__cxx03/__system_error/error_condition.h

## Purpose
Implements `std::error_condition`, the portable condition counterpart to concrete `error_code` values.

## Important APIs/Data Structures
Defines `is_error_condition_enum`, specializing it for `errc`, class `error_condition` with constructors, assignment, `assign`, `clear`, `value`, `category`, `message`, bool conversion, comparisons, `make_error_condition(errc)`, and `hash<error_condition>`.

## Control Flow
Default construction uses value 0 and `generic_category`. Enum construction routes through ADL-only `make_error_condition`. Equality requires same value and same category. Interactions with `error_code` are resolved through category equivalence functions defined across these headers.

## Dependencies
Includes hashing utilities, `errc`, `error_category`, `cstddef`, and `string`.

## Integration Points
Used for portable comparisons against `error_code` and by `system_error` messaging. `errc` is the built-in condition enum.

## Risks
Generic category default and `errc` specialization are standard-visible. ADL and category identity rules mirror `error_code`; mistakes create ambiguous overloads or wrong comparisons.

## Test/Build Signals
Tests should cover `errc` construction, custom condition enums, clear/assign, bool conversion, hash, comparisons with error_code, and generic category message behavior.
