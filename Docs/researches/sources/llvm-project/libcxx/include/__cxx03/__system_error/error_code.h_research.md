# Research: sources/llvm-project/libcxx/include/__cxx03/__system_error/error_code.h

## Purpose
Implements the value/category pair `std::error_code`, representing concrete system or library error values.

## Important APIs/Data Structures
Defines `is_error_code_enum`, class `error_code` with constructors, assignment, `assign`, `clear`, `value`, `category`, `default_error_condition`, `message`, explicit bool conversion, comparison operators, `make_error_code(errc)`, and `hash<error_code>`.

## Control Flow
Default construction uses value 0 and `system_category`. Enum construction uses ADL-only `make_error_code`. `default_error_condition` delegates to the stored category. Equality compares both value and category, while comparisons and hashing combine value/category identity.

## Dependencies
Includes hashing utilities, `errc`, `error_category`, `error_condition`, `cstddef`, and `string`.

## Integration Points
Used by `system_error`, platform APIs, and any standard or user error-code enum specialization. It cooperates with `error_condition` through category equivalence functions.

## Risks
ADL construction must not accidentally find non-ADL overloads, hence the `__adl_only` pattern. Category pointer lifetime and hash stability are important. Default category choice is standard-visible.

## Test/Build Signals
Tests should cover default and explicit construction, enum conversion for `errc`, custom `is_error_code_enum` types, comparisons with error_condition, hashing, clearing, messages, and category identity.
