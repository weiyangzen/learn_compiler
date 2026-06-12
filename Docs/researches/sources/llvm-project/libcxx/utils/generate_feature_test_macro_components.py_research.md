# Research: sources/llvm-project/libcxx/utils/generate_feature_test_macro_components.py

## Purpose
This script is libc++'s generator for feature-test macro artifacts. It produces the `<version>` header, support.limits feature-test macro tests, and documentation tables from a large in-script `feature_test_macros` database, with an alternate newer JSON-backed `FeatureTestMacros` generator present but disabled in `main()`.

## Important APIs and Data Structures
The primary legacy data structure is `feature_test_macros`, a list of dictionaries with `name`, `values`, `headers`, optional `test_suite_guard`, `libcxx_guard`, and `unimplemented`. `lit_markup` maps headers to generated test annotations such as `UNSUPPORTED: no-threads`. Helper functions such as `get_std_dialects()`, `get_for_std()`, and `get_value_before()` interpret C++ dialect progression.

The newer path defines `Std`, `Ftm`, and `Value` NewTypes plus `Metadata`, `VersionHeader`, and `FtmHeaderTest` dataclasses. `FeatureTestMacros` loads JSON data, computes `standard_ftms`, `implemented_ftms`, `ftm_metadata`, `version_header_implementation`, and per-header test data.

## Control Flow
Import-time `get_libcxx_paths()` locates the libc++ source, include, docs, and support.limits test directories and asserts they exist. `main()` calls `produce_version_header()`, `produce_tests()`, and `produce_docs()`. The legacy header path builds a synopsis and `_LIBCPP_STD_VER` blocks, undefining macros when a later dialect changes values. The test path emits one `.version.compile.pass.cpp` file per header and dialect-specific preprocessor checks. The docs path formats a status table.

The disabled JSON path would instantiate `FeatureTestMacros`, regenerate `<version>`, and write tests into the same support.limits directory.

## Dependencies
The script depends on Python `os`, `dataclasses`, `functools`, `json`, and typing primitives. It imports `headers_not_available` from `libcxx.header_information`. Its outputs depend on the source tree layout, the libc++ include directory, docs directory, and `test/std/language.support/support.limits/support.limits.general`.

## Integration Points
Generated `<version>` is part of libc++ public headers. Generated tests integrate with libc++'s `test/std` portable test suite and use `test_macros.h` plus lit annotations. Generated docs update libc++ feature-test macro documentation. The script shares unavailable-header knowledge with modules/header generation through `header_information.py`.

## Risks
The large hand-maintained macro table can drift from SD-6, implemented library behavior, or generated tests. Import-time path assertions make the script fragile outside the expected tree. Guard pairs must remain consistent: `test_suite_guard` affects portable tests while `libcxx_guard` affects `<version>`. The legacy and JSON-backed generators can diverge because only the legacy one runs.

## Test/Build Signals
Useful signals are a clean run of this script, a diff limited to expected generated files, successful compilation of the generated `*.version.compile.pass.cpp` tests across dialects, and a libc++ build that includes `<version>`. Failures usually appear as preprocessor `#error`s in support.limits tests or unexpected generated header/documentation churn.
