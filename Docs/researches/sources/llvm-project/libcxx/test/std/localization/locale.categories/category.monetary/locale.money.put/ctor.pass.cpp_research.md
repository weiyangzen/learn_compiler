# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.money.put/ctor.pass.cpp

## Purpose

This file verifies the reference-counting constructor behavior of `std::money_put<char, char*>`.

## Important APIs/Data Structures

The key API is `explicit money_put(size_t refs = 0)`. The local `my_facet` derives from `std::money_put<char, char*>` and maintains a static `count` that is incremented in the constructor and decremented in the destructor.

## Control Flow

`main` first installs a dynamically allocated `my_facet` into a `std::locale`, confirming that the locale owns and destroys facets created with the default `refs == 0`. It then creates a stack facet with `refs == 1`, installs it by pointer, and verifies that leaving the locale scope does not destroy the externally owned facet.
## Dependencies

The test only needs `<locale>`, `<cassert>`, and libc++ test macros. Direct includes are <locale>, <cassert>, "test_macros.h". Lit/build annotations: No explicit lit feature or XFAIL annotations.

## Integration Points

This validates the lifetime contract used by all locale facets: dynamically owned facets are deleted by `std::locale`, while facets constructed with nonzero refs can outlive the locale object.

## Risks

Incorrect reference-count behavior can cause leaks, double deletes, or dangling locale facet pointers.

## Test/Build Signals

The test passes when `my_facet::count` is `1` while owned or referenced and returns to `0` only after the object that should own the facet is destroyed.
