# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/global_templates/user_facet_hierarchies.cc

## Purpose
This file is part of the libstdc++ locale testsuite. It targets `global_templates/user_facet_hierarchies.cc` and uses the DejaGnu harness plus local assertions to validate a narrow piece of locale functionality.
Context note: source comment identifies the target as `Based on Langer Kreft "Standard C++ IOStreams and Locales" p 316-318`.

## Important APIs/Data Structures
- APIs: std::locale::classic(); std::use_facet<Facet>(locale); std::has_facet<Facet>(locale); std::locale::id facet registration token; VERIFY(...) test assertions from testsuite_hooks.h.
- Data structures / local types: the file is lightweight and mainly uses stack-local locale objects, facet references, or compile-time declarations instead of custom containers.

## Control Flow
The file uses a single `main` body with direct assertions rather than separate helpers. Execution is linear: construct test fixtures, perform the relevant locale or facet operations, then verify the expected postconditions.

## Dependencies
- Headers: `string`, `locale`, `testsuite_hooks.h`
- Depends on libstdc++ testsuite support from `testsuite_hooks.h` for `VERIFY` and, in wrapper files, callback helpers such as `func_callback` and `run_tests_wrapped_*`.

## Integration Points
- Integrates with the libstdc++ DejaGnu testsuite as a focused regression or conformance probe for one locale subfeature.

## Risks
- The test is narrow and assertion-driven, but it still depends on stable facet semantics and can miss issues that require larger integration scenarios.

## Test/Build Signals
- No explicit dg directives are present, so the default testsuite action is inferred from the file shape and harness conventions.
