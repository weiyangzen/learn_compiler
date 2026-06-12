# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/literals/values-char8_t.cc

## Purpose
Runtime value check for user-defined string literal suffixes, ensuring the produced strings contain the expected text.

## Important APIs/Data Structures
- `std::literals::string_literals` suffix operator `"..."s` family
- Concrete result types such as `std::string`, `std::wstring`, `std::u16string`, `std::u32string`, and optionally `std::u8string`

## Control Flow
- `test01` creates strings using the `s` literal suffix and compares each one against an explicitly constructed expected string before `main` returns.

## Dependencies
- `<testsuite_hooks.h>` for `VERIFY` and the libstdc++ testsuite harness
- DejaGnu directives embedded in comments control language mode, target requirements, or expected diagnostics/assembly scans

## Integration Points
- Validates the namespace and overload integration between `<string>` literal operators and concrete string typedefs across language modes.

## Risks
- These checks are mostly about overload visibility and type identity, so namespace pollution or conditional `char8_t` support changes can break them unexpectedly.

## Test/Build Signals
- DejaGnu mode/target signals: dg-do run { target c++14; dg-options "-fchar8_t"
- Runtime assertions: 6 `VERIFY` checks in the source file
- Successful execution without triggering `VERIFY(false)` or unexpected exceptions is the primary runtime signal
