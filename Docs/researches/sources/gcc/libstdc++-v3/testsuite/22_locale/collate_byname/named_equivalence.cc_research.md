# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/collate_byname/named_equivalence.cc

## Purpose
This file is part of the libstdc++ locale testsuite. It targets `collate_byname/named_equivalence.cc` and uses the DejaGnu harness plus local assertions to validate a narrow piece of locale functionality.
Context note: source comment identifies the target as `22.2.4.2 Template class collate_byname`.

## Important APIs/Data Structures
- APIs: std::collate<...>::compare(range1_begin, range1_end, range2_begin, range2_end); std::collate<...>::hash(begin, end); std::collate<...>::transform(begin, end); std::locale::classic(); std::use_facet<Facet>(locale); VERIFY(...) test assertions from testsuite_hooks.h.
- Data structures / local types: typedef `string_type` = `std::collate<char>::string_type`.

## Control Flow
The translation unit defines `test01` and `main` executes them in sequence. Inside those helpers, the code constructs locales or facets, performs a focused series of `VERIFY` assertions, and exits on the first logical regression signaled by the testsuite harness.

## Dependencies
- Headers: `locale`, `cstring`, `testsuite_hooks.h`
- Named locale prerequisites: de_DE.ISO8859-15.
- Locale values exercised in the body: ISO_8859(15,de_DE).
- Depends on libstdc++ testsuite support from `testsuite_hooks.h` for `VERIFY` and, in wrapper files, callback helpers such as `func_callback` and `run_tests_wrapped_*`.

## Integration Points
- Integrates with the libstdc++ DejaGnu testsuite as a focused regression or conformance probe for one locale subfeature.

## Risks
- Environment sensitivity: the test is only meaningful when the named locales exist on the host system; missing locales turn this into skipped coverage.

## Test/Build Signals
- dg directives: // { dg-require-namedlocale "de_DE.ISO8859-15" }
