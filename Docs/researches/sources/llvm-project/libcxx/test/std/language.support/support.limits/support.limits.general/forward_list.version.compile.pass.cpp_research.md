# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/forward_list.version.compile.pass.cpp

## purpose
- Compile-only libc++ conformance test for feature-test macros exposed by `<forward_list>`, with expected macro presence and values selected by `TEST_STD_VER`.

## important APIs/data structures
- Header under test: `<forward_list>`.
- Feature-test macros checked: `__cpp_lib_allocator_traits_is_always_equal`, `__cpp_lib_constexpr_forward_list`, `__cpp_lib_containers_ranges`, `__cpp_lib_default_template_type_for_algorithm_values`, `__cpp_lib_erase_if`, `__cpp_lib_incomplete_container_elements`, `__cpp_lib_list_remove_return_type`, `__cpp_lib_nonmember_container_access`.
- `TEST_STD_VER` is the controlling test-harness data point for expected macro availability.

## control flow
- No runtime `main` is required; compilation traverses mutually exclusive preprocessor branches for standard dialects.
- Each branch accepts expected macros and triggers `#error` for missing, premature, or incorrectly valued macros.

## dependencies
- Direct dependencies are `<forward_list>`, `"test_macros.h"`.
- Uses libc++ `test_macros.h` for dialect, ABI, feature, exception, or platform guards.
- Lit/test directives: none.

## integration points
- Integrates with libc++ generated feature-test macro coverage for `<forward_list>`.
- Acts as a compile-time guard against drift between implementation headers and feature macro metadata.

## risks
- Generated file: manual edits risk desynchronizing it from `generate_feature_test_macro_components.py`.
- Expected macro values are dialect-sensitive and must track WG21/libc++ implementation status.

## test/build signals
- Expected signal is successful compilation in every supported `TEST_STD_VER` branch; there is no runtime assertion path.
