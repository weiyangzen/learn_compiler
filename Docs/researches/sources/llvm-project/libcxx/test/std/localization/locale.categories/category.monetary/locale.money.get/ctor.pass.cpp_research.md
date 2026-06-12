# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.money.get/ctor.pass.cpp

## Purpose
- Verifies `std::money_get<char, const char*>` construction and locale facet ownership semantics.

## Important APIs/Data Structures
- `my_facet : std::money_get<char, const char*>` with static live-object counter.
- `std::locale` facet installation and `refs` constructor ownership behavior.

## Control Flow
- Installs a heap-allocated facet and confirms the locale deletes it at scope exit.
- Installs a stack facet constructed with `refs == 1` and confirms the locale leaves its lifetime with the caller.

## Dependencies
- Header dependencies visible in the file: `<locale>`, `<cassert>`, `"test_macros.h"`.
- Uses `test_macros.h` feature macros and lit substitutions such as wide-character availability and C++ standard level checks.

## Integration Points
- Provides lifetime coverage for the monetary input facet used by the locale-specific money parsing tests.

## Risks
- Does not parse monetary input; only constructor and ownership behavior are exercised.

## Test/Build Signals
- No explicit lit `REQUIRES`, `UNSUPPORTED`, `XFAIL`, or additional compile flag annotations are present.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

