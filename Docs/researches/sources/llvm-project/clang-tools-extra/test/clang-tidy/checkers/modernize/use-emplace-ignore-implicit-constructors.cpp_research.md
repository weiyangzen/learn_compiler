# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-emplace-ignore-implicit-constructors.cpp

## Purpose
This file tests `modernize-use-emplace` with `IgnoreImplicitConstructors: true`. It ensures the checker recommends emplace only when a temporary is constructed explicitly, not when insertion relies on an implicit converting constructor.

## Important APIs/Data Structures
The fixtures include `std::vector<int>`, `std::vector<Something>`, `Something` with explicit-looking constructors, `Convertable` with conversion operator, `Zoz`, dependent templates, and functions returning temporary objects. The important API is `push_back` to `emplace_back` conversion.

## Control Flow
The checker runs with implicit constructors ignored. Explicit `Something(...)`, `Something{...}`, and `Zoz(...)` temporaries expect warnings and fixes, while raw scalar insertions like `v.push_back(42)` and conversion-based insertions such as `Convertable()` do not.

## Dependencies
The file depends on `<vector>` behavior conceptually but does not need to define all standard library internals in the excerpted fixture style used by clang-tidy tests. It relies on semantic constructor analysis.

## Integration Points
It integrates use-emplace matching with checker configuration, constructor explicitness/implicit conversion reasoning, nested temporaries, and template-dependent call suppression.

## Risks
Without this option, the checker might suggest `emplace_back(42)` where `push_back(42)` intentionally uses an implicit conversion. That can change overload resolution or readability. Dependent contexts are also risky because constructibility may not be known at the written template definition.

## Test/Build Signals
The `RUN` line configures `modernize-use-emplace.IgnoreImplicitConstructors: true`. Passing requires warnings only on explicit temporary construction cases and corresponding `emplace_back` fixes.
