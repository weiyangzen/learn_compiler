# Research: sources/llvm-project/libcxxabi/test/inherited_exception.pass.cpp

## Purpose
Tests C++ ABI handler matching for exceptions caught as same type, unambiguous public base, ambiguous base, inaccessible base, pointer conversions, and `nullptr_t` cases.

## Important APIs/Data Structures
Defines `Base`, `Base2`, `Child`, and related functions that throw objects or pointers and validate catch-handler selection with assertions.

## Control Flow
Helper functions throw specific object or pointer forms; `main` invokes them and asserts which catch clause runs according to C++ ABI 15.3 rules.

## Dependencies
Direct includes/imports: assert.h. Lit annotations: UNSUPPORTED: no-exceptions. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
Changes in exception matching for private/protected/ambiguous bases can silently alter catch selection. The file documents the ABI clauses it is probing.

## Test/Build Signals
Regular `.pass.cpp` requiring exceptions; assertion failures indicate handler-matching regressions.
