# Research: sources/gcc/libstdc++-v3/testsuite/tr2/direct_bases/requirements/explicit_instantiation.cc

## Purpose
This compile-only TR2 type-traits test verifies explicit instantiation support for `std::tr2::direct_bases`.

## Important APIs/Data Structures
Key aliases in the file include `test_type = short`. Local helper types such as `direct_bases` shape overload resolution or type identity in this translation unit.

## Control Flow
There is no runtime path here; the translation unit succeeds only if the explicit template instantiation compiles and links as required.

## Dependencies
Primary includes are `<tr2/type_traits>`. The file also depends on C++11-capable compilation for the targeted TR1/TR2 behavior.

## Integration Points
This file is wired into the libstdc++ testsuite through DejaGnu comment directives and the conventional test-driver shape used by surrounding conformance tests. Its integration target is the experimental TR2 type-traits layer, where typelist structure and nested typedef exposure must remain stable across language modes.

## Risks
Because this is compile-only coverage, it can miss runtime bugs such as incorrect state transitions, allocator bookkeeping mistakes, or bad return values.

## Test/Build Signals
- Test mode: `compile`.
- DejaGnu directive: `dg-do compile { target c++11 }`.
