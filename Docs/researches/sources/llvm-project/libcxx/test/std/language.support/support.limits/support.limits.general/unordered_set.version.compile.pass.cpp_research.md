# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/unordered_set.version.compile.pass.cpp

## Purpose

This generated compile test verifies the feature-test macros exposed by `<unordered_set>`. It tracks standard support for unordered associative container features, including allocator equality traits, node extraction, nonmember access, erasure helpers, generic lookup, ranges support, and heterogeneous erasure/insertion.

## Important APIs/Data Structures

No runtime container objects are constructed. The important API surface is the feature macro set: `__cpp_lib_allocator_traits_is_always_equal`, `__cpp_lib_node_extract`, `__cpp_lib_nonmember_container_access`, `__cpp_lib_erase_if`, `__cpp_lib_generic_unordered_lookup`, `__cpp_lib_containers_ranges`, `__cpp_lib_associative_heterogeneous_erasure`, and `__cpp_lib_associative_heterogeneous_insertion`.

## Control Flow

The file branches on `TEST_STD_VER`. Pre-C++17 modes reject every listed macro. C++17 requires allocator always-equal, node extraction, and nonmember container access. C++20 adds `erase_if` and generic unordered lookup. C++23 adds containers-ranges and conditionally expects heterogeneous erasure for non-libc++ implementations. C++26 continues those expectations and conditionally checks heterogeneous insertion for non-libc++ implementations while libc++ still marks it unimplemented.

## Dependencies

The source includes `<unordered_set>` and `"test_macros.h"`. It depends on `_LIBCPP_VERSION` to encode libc++ implementation gaps for heterogeneous erasure and insertion, and on the test harness compiling in multiple standard modes.

## Integration Points

As part of `support.limits.general`, this file validates that the `<unordered_set>` header publishes a feature-test macro contract consistent with libc++'s feature metadata. It parallels the unordered-map test but omits unordered-map-specific `try_emplace` and tuple-like checks.

## Risks

Implementation-status conditionals can become stale when libc++ adds heterogeneous unordered container APIs. Since this test is generated, manual fixes would be fragile; the authoritative feature-test metadata should be updated instead. Another risk is accidental macro leakage from shared container headers, which would fail older-standard branches.

## Test/Build Signals

The test passes by compiling cleanly. Build failures are preprocessor `#error`s that identify unexpected macro definitions, missing required definitions, or exact value mismatches for the active standard mode.
