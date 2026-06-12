# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.messages/locale.messages/ctor.pass.cpp

## Purpose
- Verifies `std::messages<char>` construction and locale facet ownership semantics.

## Important APIs/Data Structures
- `my_facet : std::messages<char>` with static live-object counter.
- `std::locale` facet installation with default and `refs == 1` construction.

## Control Flow
- Installs a heap facet into a locale and confirms destruction at scope exit.
- Installs a stack facet constructed with `refs == 1` and confirms the locale does not take deleting ownership.

## Dependencies
- Header dependencies visible in the file: `<locale>`, `<cassert>`, `"test_macros.h"`.
- Uses `test_macros.h` feature macros and lit substitutions such as wide-character availability and C++ standard level checks.

## Integration Points
- Protects the same facet lifetime model used by other locale categories.

## Risks
- Does not exercise catalog lookup; only constructor/lifetime behavior is covered.

## Test/Build Signals
- No explicit lit `REQUIRES`, `UNSUPPORTED`, `XFAIL`, or additional compile flag annotations are present.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

