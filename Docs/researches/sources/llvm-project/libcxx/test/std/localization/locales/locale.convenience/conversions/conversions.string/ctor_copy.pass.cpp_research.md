# Research: sources/llvm-project/libcxx/test/std/localization/locales/locale.convenience/conversions/conversions.string/ctor_copy.pass.cpp

## Purpose
Verifies `wstring_convert` is not copy constructible or copy assignable.

## Important APIs/Data Structures
- `std::wstring_convert<std::codecvt_utf8<wchar_t>>`, `std::is_copy_constructible`, and `std::is_copy_assignable`.

## Control Flow
- Compile-time assertions reject copy construction and copy assignment.

## Dependencies
- Depends on `<cassert>`, `<codecvt>`, `<locale>`, `<type_traits>`, and `test_macros.h`.

## Integration Points
- Locks ownership semantics for the converter-owned codecvt pointer.

## Risks
- Accidentally enabling copying would imply ambiguous facet ownership and state copying.

## Test/Build Signals
- Lit/build directives in the file: UNSUPPORTED: c++03; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS -D_LIBCPP_ENABLE_CXX26_REMOVED_CODECVT -D_LIBCPP_ENABLE_CXX26_REMOVED_WSTRING_CONVERT; XFAIL: no-wide-characters.
- Primary compile dependencies/imports: <cassert>, <codecvt>, <locale>, <type_traits>, "test_macros.h".
- Compile-time assertions are the signal.
