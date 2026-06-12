# Research: sources/llvm-project/libcxx/test/std/localization/locale.stdcvt/codecvt_utf8.pass.cpp

## Purpose
Tests construction and locale ownership of `std::codecvt_utf8<wchar_t>` without unexpected standalone allocations.

## Important APIs/Data Structures
- `std::codecvt_utf8<wchar_t>`, `std::locale`, and `globalMemCounter`.

## Control Flow
- Constructs a stack codecvt facet, then a heap-installed locale facet, and checks allocation counts before and after scope exit.

## Dependencies
- Depends on `<codecvt>`, `<cstdlib>`, `<cassert>`, `count_new.h`, and `test_macros.h`.

## Integration Points
- Covers the deprecated UTF-8 codecvt facet as a locale-owned facet.

## Risks
- Wide-character availability and allocation accounting make this test non-portable.

## Test/Build Signals
- Lit/build directives in the file: ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS -D_LIBCPP_ENABLE_CXX26_REMOVED_CODECVT; XFAIL: no-wide-characters.
- Primary compile dependencies/imports: <codecvt>, <cstdlib>, <cassert>, "count_new.h", "test_macros.h".
- Memory counter assertions validate lifetime and allocation behavior.
