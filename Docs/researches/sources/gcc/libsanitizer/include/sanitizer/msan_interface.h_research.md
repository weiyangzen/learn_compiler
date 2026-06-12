# Research: sources/gcc/libsanitizer/include/sanitizer/msan_interface.h

## Purpose
This header defines the public runtime interface for MemorySanitizer (MSan). It gives user code, custom allocators, tests, fiber schedulers, and low-level runtime glue explicit control over initialization state, shadow propagation, origin tracking, reporting behavior, and special execution contexts that compiler instrumentation alone cannot represent.

## Important APIs/Data Structures
The APIs cluster around MSan’s two core data models: shadow state and origin state.

- Origin management: `__msan_set_origin`, `__msan_get_origin`, `__msan_origin_is_descendant_or_same`, `__msan_get_track_origins`, and `__msan_get_umr_origin` expose and query origin metadata for uninitialized values.
- Shadow-state mutation: `__msan_unpoison`, `__msan_unpoison_string`, `__msan_unpoison_param`, `__msan_poison`, and `__msan_partial_poison` explicitly mark memory or parameters initialized or uninitialized.
- Validation/reporting: `__msan_test_shadow`, `__msan_check_mem_is_initialized`, `__msan_set_expect_umr`, `__msan_set_keep_going`, `__msan_print_shadow`, and `__msan_dump_shadow`.
- Runtime-environment hooks: `__msan_has_dynamic_component`, `__msan_allocated_memory`, `__sanitizer_dtor_callback`, `__sanitizer_dtor_callback_fields`, `__sanitizer_dtor_callback_vptr`, `__msan_default_options`, and the deprecated `__msan_set_death_callback`.
- Shadow propagation and interceptor control: `__msan_copy_shadow`, `__msan_scoped_disable_interceptor_checks`, and `__msan_scoped_enable_interceptor_checks`.
- Fiber switching support: `__msan_start_switch_fiber` and `__msan_finish_switch_fiber`.

There are no structs or classes, but the interface clearly assumes internal shadow-memory and origin-chain data structures maintained by the MSan runtime.

## Control Flow
This header exposes several distinct control flows:

For allocator integration, newly allocated memory should be reported through `__msan_allocated_memory`, after which consumers can unpoison fully initialized portions or leave memory poisoned until initialization happens.

For validation, callers can probe shadow state with `__msan_test_shadow` or enforce correctness with `__msan_check_mem_is_initialized`. Test code can bracket expected-failure scenarios with `__msan_set_expect_umr(1)` and `__msan_set_expect_umr(0)`.

For origin tracking, callers can assign explicit origins and later query ancestry relationships through `__msan_origin_is_descendant_or_same`, which reflects the chained-origin model mentioned in the comments.

For nonstandard execution contexts, code performing user-space fiber switches calls `__msan_start_switch_fiber` before the switch and `__msan_finish_switch_fiber` after it to preserve the sanitizer’s view of active stack state.

For interceptor suppression, the disable/enable interceptor-check calls form a scoped pair that temporarily prevents interceptors from reporting uninitialized-memory violations.

## Dependencies
This header includes `<sanitizer/common_interface_defs.h>` for calling conventions and shared types such as `size_t`, `intptr_t`, and `uint32_t`. It depends on the MSan runtime for all function implementations and on compiler instrumentation or low-level runtime code to call these entry points in the correct places.

## Integration Points
This is the most integration-heavy of the four headers. It connects to:
- Custom allocators and object-lifecycle code through `__msan_allocated_memory` and destructor callbacks.
- Handwritten memory-copy or shadow-transfer logic through `__msan_copy_shadow`.
- Tests and debugging tools through `__msan_set_expect_umr`, `__msan_print_shadow`, and `__msan_dump_shadow`.
- Coroutine or fiber runtimes through the fiber-switch APIs.
- Interceptors and low-level library shims through the interceptor-check suppression calls.
- Program configuration through `__msan_default_options`.

The comments also reveal compatibility boundaries. `__msan_set_keep_going` only affects modules compiled with the corresponding compiler flag, and `__msan_poison` is marked legacy because it does not update origin information.

## Risks
This interface is powerful enough to create false positives or false negatives if misused. Incorrect unpoisoning can hide real use-of-uninitialized-memory bugs, while incorrect poisoning can manufacture reports that do not reflect program behavior.

Origin handling has its own risk surface. Using the legacy `__msan_poison` instead of `__msan_allocated_memory` loses origin fidelity, which can degrade diagnostic usefulness. The fiber-switch and destructor callbacks are also delicate: if a scheduler or runtime calls them at the wrong time, MSan’s model of stack or object state can diverge from reality.

The API’s broad surface suggests another risk: many entry points are specialized and intended for low-level integration code, not ordinary application logic. Using them casually can compromise sanitizer accuracy.

## Test/Build Signals
This header is pure interface code with C linkage support and no inline implementation, so the primary build signal is successful linkage against MSan-enabled runtimes. Strong test signals include:
- Correct reporting from `__msan_check_mem_is_initialized` on intentionally poisoned vs. unpoisoned buffers.
- Expected behavior of origin queries when origin tracking is enabled.
- Stable diagnostics from `__msan_print_shadow` and `__msan_dump_shadow` in debugging scenarios.
- Correct preservation of sanitizer state across `__msan_start_switch_fiber` and `__msan_finish_switch_fiber`.
- Proper allocator integration through `__msan_allocated_memory`.

The file itself contains one explicit maintenance signal: `__msan_set_death_callback` is deprecated in favor of `__sanitizer_set_death_callback`, so downstream code should avoid introducing new dependencies on the older symbol.
