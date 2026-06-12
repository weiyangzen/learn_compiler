# Research: sources/llvm-project/libcxx/test/support/parse_integer.h

## Purpose
Supplies a generic `parse_integer` helper that maps a requested integer type to the corresponding standard string-to-integer function.

## Important APIs/Data Structures
`detail::parse_integer_impl<T>` is specialized for `int`, `long`, `long long`, `unsigned int`, `unsigned long`, and `unsigned long long`. The public function is `parse_integer<T, CharT>`.

## Control Flow
The public function instantiates the implementation specialization for `T` and invokes it on a `std::basic_string<CharT>`. Specializations call `std::stoi`, `stol`, `stoll`, `stoul`, or `stoull`.

## Dependencies
Depends on `<string>`.

## Integration Points
Format, chrono, locale, and parsing tests can use this helper to avoid hand-selecting the correct conversion routine for each integer type.

## Risks
Only the listed integer types are supported. Exceptions and range handling are those of the underlying standard conversion functions.

## Test/Build Signals
Compilation fails for unsupported `T`; runtime failures come from standard conversion exceptions in consuming tests.
