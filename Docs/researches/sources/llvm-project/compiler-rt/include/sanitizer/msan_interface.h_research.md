# Research: sources/llvm-project/compiler-rt/include/sanitizer/msan_interface.h

## Purpose
This header declares LLVM compiler-rt's public MemorySanitizer interface. It lets low-level code, custom allocators, tests, interceptors, and fiber runtimes manipulate and inspect MSan shadow/origin state in cases that compiler instrumentation cannot fully model.

## Important APIs/Data Structures
The API is a C ABI over runtime-owned shadow memory and origin metadata:

- Origin APIs: `__msan_set_origin()`, `__msan_get_origin()`, `__msan_origin_is_descendant_or_same()`, `__msan_get_track_origins()`, and `__msan_get_umr_origin()` assign, query, and relate origin identifiers for uninitialized-memory reports.
- Shadow mutation APIs: `__msan_unpoison()`, `__msan_unpoison_string()`, `__msan_unpoison_param()`, `__msan_poison()`, `__msan_partial_poison()`, and `__msan_allocated_memory()` explicitly mark memory or call parameters initialized or uninitialized.
- Validation and diagnostics: `__msan_test_shadow()`, `__msan_check_mem_is_initialized()`, `__msan_set_expect_umr()`, `__msan_set_keep_going()`, `__msan_print_shadow()`, and `__msan_dump_shadow()` expose checking, expected-error, continuation, and debug-printing behavior.
- Object lifetime hooks: `__sanitizer_dtor_callback()`, `__sanitizer_dtor_callback_fields()`, and `__sanitizer_dtor_callback_vptr()` let instrumented destructor paths report destroyed memory or vptr state.
- Configuration and process hooks: `__msan_default_options()` supplies runtime options, and deprecated `__msan_set_death_callback()` installs a death callback.
- Shadow propagation and interceptor control: `__msan_copy_shadow()`, `__msan_scoped_disable_interceptor_checks()`, and `__msan_scoped_enable_interceptor_checks()` support manual shadow copying and temporary suppression of interceptor checks.
- Fiber support: `__msan_start_switch_fiber()` and `__msan_finish_switch_fiber()` communicate stack switches to the runtime.

No concrete structs are exposed. The important data structures are implicit: shadow bytes, origin ids, origin chains, per-thread latest-UMR state, interceptor-check state, and fiber stack descriptors.

## Control Flow
Allocator integration normally calls `__msan_allocated_memory(data, size)` for new allocations, which marks memory uninitialized with an origin at the call site. Code can then call unpoison APIs for bytes known to be initialized. The legacy `__msan_poison()` path marks bytes uninitialized without updating origins, so it is less useful for diagnostics.

Validation flow either probes memory with `__msan_test_shadow()`, which returns the first poisoned offset or `-1`, or enforces initialization with `__msan_check_mem_is_initialized()`, which reports on failure. Tests can bracket expected uninitialized-memory reports with `__msan_set_expect_umr(1)` and `__msan_set_expect_umr(0)`.

Origin flow assigns raw origins, queries the raw origin for an address, checks whether origin tracking is active, and can test whether two origin ids are in the same chained-origin lineage. `__msan_get_umr_origin()` exposes the latest uninitialized-memory-read origin for the calling thread.

Manual copy flow uses `__msan_copy_shadow(dst, src, size)` to propagate shadow and origin metadata for overlapping or non-overlapping application-memory copies without moving the application bytes themselves. Fiber flow calls `__msan_start_switch_fiber()` before switching stacks and `__msan_finish_switch_fiber()` after switching to synchronize MSan's stack model.

## Dependencies
The header includes `<sanitizer/common_interface_defs.h>` for `SANITIZER_CDECL` and shared fixed-width or size-related types such as `size_t`, `intptr_t`, and `uint32_t`. It depends on the MSan runtime and on compiler-generated instrumentation to maintain the shadow/origin state that these entry points manipulate.

It also depends on shared sanitizer process APIs by deprecating `__msan_set_death_callback()` in favor of `__sanitizer_set_death_callback`, which is declared outside this file.

## Integration Points
This file is an integration contract for code that sits close to allocation, object lifetime, and execution-context machinery:

- Custom allocators should use `__msan_allocated_memory()` and targeted unpoisoning to keep shadow state accurate.
- Handwritten memory movement, assembly shims, or interceptor implementations can use `__msan_copy_shadow()` when normal instrumentation cannot see the copy.
- Test suites can use shadow probes, expected-UMR toggles, and debug dumps to assert MSan behavior.
- Fiber and coroutine schedulers can use the stack-switch APIs so MSan does not confuse inactive stacks with the current execution stack.
- C++ destructor instrumentation integrates through the `__sanitizer_dtor_callback*` hooks.
- Runtime configuration can be supplied by defining `__msan_default_options()`.

## Risks
This interface can easily create false positives or false negatives. Overuse of `__msan_unpoison()` hides real uninitialized-memory bugs, while incorrect poisoning or partial poisoning can report bugs that do not exist. The legacy `__msan_poison()` call loses origin information, reducing diagnostic quality compared with `__msan_allocated_memory()`.

Origin ids and shadow bytes are low-level runtime concepts. Setting raw origins incorrectly, copying shadow for the wrong range, or failing to handle overlapping regions as intended can desynchronize metadata from application memory. Fiber APIs are similarly sensitive: missing or misordered switch calls can make stack-state tracking inaccurate.

`__msan_set_keep_going()` has a documented limitation: it does not affect errors in modules compiled without the corresponding compiler flag. Tests or users expecting global process behavior from that function may misinterpret results.

## Test/Build Signals
The header is pure declarations with C linkage, so local compile checks should cover C and C++ inclusion and availability of `common_interface_defs.h`. Link checks require an MSan runtime exporting the declared symbols.

Useful behavioral signals include correct `__msan_test_shadow()` offsets for poisoned and unpoisoned ranges, expected reports from `__msan_check_mem_is_initialized()`, preserved origin ancestry when origin tracking is enabled, successful shadow propagation through `__msan_copy_shadow()`, stable behavior across fiber start/finish pairs, and correct honoring of `__msan_default_options()`. New code should avoid adding dependencies on deprecated `__msan_set_death_callback()`.
