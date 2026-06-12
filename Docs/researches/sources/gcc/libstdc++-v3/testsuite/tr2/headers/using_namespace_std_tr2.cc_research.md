# Research: sources/gcc/libstdc++-v3/testsuite/tr2/headers/using_namespace_std_tr2.cc

## Purpose
This compile-only test checks that `std::tr2` is a usable namespace and can be imported with a `using namespace` directive after including the TR2 type-traits header.

## Important APIs/Data Structures
- Includes `<tr2/type_traits>`.
- Uses `using namespace std::tr2;` inside namespace `gnu`.

## Control Flow
- There is no runtime flow.
- The test passes if the translation unit compiles.

## Dependencies
- Depends on the namespace layout exported by `<tr2/type_traits>`.

## Integration Points
- Catches namespace-definition regressions where the TR2 entities might stop being grouped under `std::tr2`.
- Complements broader include tests by actually naming the namespace.

## Risks
- It only checks one TR2 header, so another header could still export inconsistent namespaces.
- No identifiers from the namespace are referenced, so some ADL or declaration issues would go unnoticed.

## Test/Build Signals
- `dg-do compile { target c++11 }`.
- A compiler error indicates namespace exposure or header-definition problems.
