# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/unordered_map.version.compile.pass.cpp

## Purpose

This generated compile test verifies feature-test macros made visible by `<unordered_map>`. It covers allocator traits, node extraction, nonmember container access, unordered-map insertion features, erasure helpers, ranges construction/insertion support, heterogeneous lookup/erasure/insertion, and tuple-like support as they become available across C++17 through C++26.

## Important APIs/Data Structures

The file does not instantiate `std::unordered_map`; it validates the public feature macros associated with the header. Key macros include `__cpp_lib_allocator_traits_is_always_equal`, `__cpp_lib_node_extract`, `__cpp_lib_nonmember_container_access`, `__cpp_lib_unordered_map_try_emplace`, `__cpp_lib_erase_if`, `__cpp_lib_generic_unordered_lookup`, `__cpp_lib_containers_ranges`, `__cpp_lib_associative_heterogeneous_erasure`, `__cpp_lib_associative_heterogeneous_insertion`, and `__cpp_lib_tuple_like`.

## Control Flow

The test is a preprocessor matrix keyed by `TEST_STD_VER`. C++14 and earlier branches require all listed macros to be absent. C++17 enables the allocator, node-handle, nonmember-access, and `try_emplace` macros. C++20 adds `erase_if` and generic unordered lookup. C++23 adds containers-ranges and conditionally checks heterogeneous erasure and tuple-like support. The C++26 branch additionally conditionally checks heterogeneous insertion and expects the C++26 tuple-like value where the implementation supports it.

## Dependencies

The file includes `<unordered_map>` and `"test_macros.h"`. It depends on libc++ configuration macro `_LIBCPP_VERSION` to suppress expectations for facilities documented as unimplemented in libc++, while non-libc++ implementations are expected to expose the standard macros.

## Integration Points

The test integrates with libc++'s generated support-limits suite and validates the macro contract of the `<unordered_map>` public header. Its `_LIBCPP_VERSION` conditionals are integration points with libc++ implementation-status tracking: they intentionally distinguish standard expectations from current libc++ availability.

## Risks

The major risk is stale generated metadata when unordered associative container work lands. If libc++ implements heterogeneous erasure, heterogeneous insertion, or tuple-like support but this generated test still expects absence under `_LIBCPP_VERSION`, libc++ builds will fail. Conversely, prematurely defining these macros would mislead downstream code into using APIs that may not exist.

## Test/Build Signals

A passing compile confirms correct macro absence and exact values for each tested language mode. Failures produce targeted `#error` messages identifying the macro, standard mode, and whether the problem is missing, unexpected, unimplemented-in-libc++, or value mismatch.
