# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/moneypunct/requirements/false/explicit_instantiation.cc

## Purpose
This file is part of the libstdc++ locale testsuite. It targets `moneypunct/requirements/false/explicit_instantiation.cc` and uses the DejaGnu harness plus local assertions to validate a narrow piece of locale functionality.

## Important APIs/Data Structures
- Data structures / local types: the file is lightweight and mainly uses stack-local locale objects, facet references, or compile-time declarations instead of custom containers.

## Control Flow
The file has a small, direct control path typical of testsuite coverage for `moneypunct/requirements/false/explicit_instantiation.cc`: construct a narrow fixture, exercise one API family, and assert the expected outcome.

## Dependencies
- Headers: `locale`

## Integration Points
- Integrates with the libstdc++ DejaGnu testsuite as a focused regression or conformance probe for one locale subfeature.

## Risks
- The test is narrow and assertion-driven, but it still depends on stable facet semantics and can miss issues that require larger integration scenarios.

## Test/Build Signals
- dg directives: // { dg-do compile }
