# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/memory.version.compile.pass.cpp

## Purpose
This generated test checks the extensive feature-test macro surface provided by `<memory>`. It validates smart pointer, allocator, raw memory, ranges, alignment, and C++26 ownership/alignment features across language modes.

## Important APIs and data structures
The tested macros include `__cpp_lib_make_unique`, `__cpp_lib_allocator_traits_is_always_equal`, `__cpp_lib_addressof_constexpr`, `__cpp_lib_enable_shared_from_this`, `__cpp_lib_raw_memory_algorithms`, `__cpp_lib_shared_ptr_arrays`, `__cpp_lib_shared_ptr_weak_type`, `__cpp_lib_to_address`, `__cpp_lib_assume_aligned`, `__cpp_lib_atomic_value_initialization`, `__cpp_lib_constexpr_dynamic_alloc`, `__cpp_lib_constexpr_memory`, `__cpp_lib_smart_ptr_for_overwrite`, `__cpp_lib_ranges`, `__cpp_lib_allocate_at_least`, `__cpp_lib_out_ptr`, `__cpp_lib_smart_ptr_owner_equality`, `__cpp_lib_is_sufficiently_aligned`, and `__cpp_lib_transparent_operators`. Values span `201210L` through C++26 values such as `202306L`, `202311L`, `202406L`, and `202411L`.

## Control flow
The source includes `<memory>` and `test_macros.h`, then follows the generated `TEST_STD_VER` ladder. Each dialect branch checks for the precise set of available macros and the correct value revisions. Some C++23/C++26 features are conditionally rejected under `_LIBCPP_VERSION` when libc++ has not implemented them.

## Dependencies
Dependencies are `<memory>`, `test_macros.h`, the support-limits generator, and libc++ implementation availability conditionals.

## Integration points
This file is central to support-limits coverage because `<memory>` aggregates many library feature areas. It must align with `<version>`, allocator/container tests, ranges tests, and smart-pointer implementation status.

## Risks
The broad feature set increases drift risk when one macro is updated in `<version>` but not `<memory>`. C++26 macros such as owner equality and sufficiently aligned support should not be exposed until the corresponding APIs are complete.

## Test/build signals
The compile-pass signal is strict: any unexpected macro, missing macro, or stale value emits `#error`. No runtime execution is involved.
