# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.ctype/locale.codecvt/locale.codecvt.members/wchar_t_unshift.pass.cpp

## Purpose
- Checks end-of-shift behavior for the stateless conversion facet.

## Important APIs/Data Structures
- Facet type alias `F = std::codecvt<wchar_t, char, std::mbstate_t>`.
- `std::locale::classic()`, `std::use_facet<F>`, `std::mbstate_t`, and `F::result` where conversion members are called.

## Control Flow
- Allocates a small external output buffer, calls `unshift`, expects `F::ok`, and checks `to_next` remains at the buffer start.

## Dependencies
- Header dependencies visible in the file: `<locale>`, `<string>`, `<vector>`, `<cassert>`, `"test_macros.h"`.
- Uses `test_macros.h` feature macros and lit substitutions such as wide-character availability and C++ standard level checks.

## Integration Points
- Anchors the libc++ conformance contract for the `std::codecvt<wchar_t, char, std::mbstate_t>` specialization used by locale-aware streams and conversion code.
- Complements neighboring codecvt type and virtual tests by checking the public member wrapper behavior.

## Risks
- Wide-character tests are unavailable on targets marked `no-wide-characters` and can vary with platform C library conversion semantics.

## Test/Build Signals
- Lit annotations: `XFAIL: no-wide-characters`.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

