# Research: sources/llvm-project/libcxx/test/libcxx/feature_test_macro/test_data.json

## Purpose
Provides fixture data for libc++ feature-test-macro generator tests, describing standard macros, headers, dialect availability, and implementation status.

## Important APIs/Data Structures
Important data structures are the JSON records themselves; top-level shape has 8 entries/keys with sample keys or records [{'name': '__cpp_lib_any', 'values': {'c++17': {'201606': [{'implemented': True}]}}, 'headers': ['any']}, {'name': '__cpp_lib_barrier', 'values': {'c++20': {'201907': [{'implemented': True}]}, 'c++26': {'299900': [{'implemented': True}]}}, 'headers': ['barrier'], 'test_suite_guard': '!defined(_LIBCPP_VERSION) || (_LIBCPP_HAS_THREADS && _LIBCPP_AVAILABILITY_HAS_SYNC)', 'libcxx_guard': '_LIBCPP_HAS_THREADS && _LIBCPP_AVAILABILITY_HAS_SYNC'}, {'name': '__cpp_lib_clamp', 'values': {'c++17': {'201603': [{'implemented': True}]}}, 'headers': ['algorithm']}, {'name': '__cpp_lib_format', 'values': {'c++20': {'201907': [{'number': 'P0645R10', 'title': 'Text Formatting', 'implemented': True}, {'number': 'P1361R2', 'title': 'Integration of chrono with text formatting', 'implemented': False}], '202106': [{'number': 'P2216R3', 'title': 'std::format improvements', 'implemented': True}], '202110': [{'number': 'P2372R3', 'title': 'Fixing locale handling in chrono formatters', 'implemented': False}, {'number': 'P2418R2', 'title': 'FAdd support for std::generator-like types to std::format', 'implemented': True}]}, 'c++23': {'202207': [{'number': 'P2419R2', 'title': 'Clarify handling of encodings in localized formatting of chrono types', 'implemented': False}]}, 'c++26': {'202306': [{'number': 'P2637R3', 'title': 'Member Visit', 'implemented': True}], '202311': [{'number': 'P2918R2', 'title': 'Runtime format strings II', 'implemented': True}]}}, 'headers': ['format']}, {'name': '__cpp_lib_parallel_algorithm', 'values': {'c++17': {'201603': [{'implemented': True}]}}, 'headers': ['algorithm', 'numeric']}, {'name': '__cpp_lib_to_chars', 'values': {'c++17': {'201611': [{'implemented': False}]}}, 'headers': ['charconv']}, {'name': '__cpp_lib_variant', 'values': {'c++17': {'202102': [{'title': '``std::visit`` for classes derived from ``std::variant``', 'implemented': True}]}, 'c++20': {'202106': [{'number': '', 'title': 'Fully constexpr ``std::variant``', 'implemented': False}]}, 'c++26': {'202306': [{'number': '', 'title': 'Member visit', 'implemented': True}]}}, 'headers': ['variant']}, {'name': '__cpp_lib_zz_missing_FTM_in_older_standard', 'values': {'c++17': {'2017': [{'title': 'Some FTM missing a paper in an older Standard mode, which should result in the FTM never being defined.', 'implemented': False}]}, 'c++20': {'2020': [{'title': '', 'implemented': True}]}, 'c++26': {'2026': [{'title': '', 'implemented': True}]}}, 'headers': []}].

## Control Flow
No code executes in this file. Adjacent Python tests load it through `FeatureTestMacros` and compare generated metadata, implementation lists, and header/version output against expected values.

## Dependencies
Depends on the schema expected by `generate_feature_test_macro_components.py` and the adjacent `.sh.py` unittest drivers.

## Integration Points
It is the shared contract between feature-test macro metadata and generated libc++ tests such as `<version>` and per-header macro checks.

## Risks
Schema drift, incorrect dialect values, or stale implementation flags can cause broad generated-test churn. Because this is shared data, a small edit can affect many generated outputs.

## Test/Build Signals
Validated indirectly by adjacent Python lit tests that consume this JSON fixture.
