# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/codecvt/requirements/explicit_instantiation.cc

## Purpose
This compile-only requirements test verifies that the library permits explicit instantiation of the targeted template outside the built-in `char` and `wchar_t` specializations. The point is API surface availability, not runtime behavior.
Context note: source comment identifies the target as `22.2.1.5  Template class codecvt`.

## Important APIs/Data Structures
- Data structures / local types: the file is lightweight and mainly uses stack-local locale objects, facet references, or compile-time declarations instead of custom containers.

## Control Flow
There is no behavioral control flow beyond template instantiation. Compilation succeeds only if the library exposes the tested template specialization for user-instantiation.

## Dependencies
- Headers: `locale`

## Integration Points
- Integrates with the libstdc++ DejaGnu testsuite as a focused regression or conformance probe for one locale subfeature.

## Risks
- Encoding sensitivity: regressions can depend on charset conversion support, endianness expectations, or platform codecvt behavior.

## Test/Build Signals
- dg directives: // { dg-do compile }
