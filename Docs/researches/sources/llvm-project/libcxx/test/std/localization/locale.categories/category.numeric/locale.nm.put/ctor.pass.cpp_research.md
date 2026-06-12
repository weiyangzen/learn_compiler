# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/ctor.pass.cpp

## Purpose

This file verifies the reference-counting constructor behavior of `std::num_put<char, char*>`.

## Important APIs/Data Structures

The relevant API is the facet constructor `explicit num_put<char, char*>(size_t refs = 0)`. The derived `my_facet` increments a static `count` on construction and decrements it on destruction to expose ownership behavior.

## Control Flow

`main` installs a dynamically allocated `my_facet` into a `std::locale` and verifies the locale deletes it when destroyed. It then constructs a stack facet with `refs == 1`, installs its address into a locale, and verifies the locale does not delete that externally owned object.
## Dependencies

The test depends on `<locale>`, `<cassert>`, and libc++ test macros. Direct includes are <locale>, <cassert>, "test_macros.h". Lit/build annotations: No explicit lit feature or XFAIL annotations.

## Integration Points

This validates the common locale-facet ownership convention used by callers that add custom facets to a locale.

## Risks

Incorrect handling of `refs` would cause leaks, premature destruction, or double deletion when facets are shared with `std::locale`.

## Test/Build Signals

`my_facet::count` must be `1` while the facet is alive and return to `0` after the owning scope exits.
