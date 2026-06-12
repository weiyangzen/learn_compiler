# Research: sources/gcc/libsanitizer/include/sanitizer/asan_interface.h

## Purpose
Defines the public AddressSanitizer runtime interface used by applications, debuggers, test scaffolding, and low-level integrations to poison memory, inspect reports, query allocation metadata, and control a few runtime behaviors.

## Important APIs/data structures
The API breaks into clear families. Memory poisoning: `__asan_poison_memory_region`, `__asan_unpoison_memory_region`, and convenience macros `ASAN_POISON_MEMORY_REGION` / `ASAN_UNPOISON_MEMORY_REGION`. Query and debugger support: `__asan_address_is_poisoned`, `__asan_region_is_poisoned`, `__asan_describe_address`, report-presence getters, and `__asan_locate_address`. Allocation provenance: `__asan_get_alloc_stack`, `__asan_get_free_stack`, and `__asan_update_allocation_context`. Runtime control/reporting: `__asan_report_error`, `__asan_set_death_callback`, `__asan_set_error_report_callback`, `__asan_on_error`, `__asan_print_accumulated_stats`, and `__asan_default_options`. Fake-stack and no-return helpers: `__asan_get_current_fake_stack`, `__asan_addr_is_in_fake_stack`, and `__asan_handle_no_return`.

## Control flow
As a public header, it does not execute code, but the comments define intended sequencing. Clients poison and unpoison owned memory regions, debugger tooling queries current report state after a failure, and custom runtimes can attach callbacks or default options before errors occur. Fiber-style fake-stack handling is mediated indirectly through the common sanitizer interface rather than this file.

## Dependencies
Includes only `sanitizer/common_interface_defs.h` and uses `extern "C"` for ABI stability. The header intentionally exposes no ASan-private structs.

## Integration points
This file is the formal ABI between user code and the ASan runtime. The macros make source code portable between sanitized and unsanitized builds. Debuggers and failure-analysis tooling depend on the report getters and address-location APIs, while allocators and custom containers often use the poisoning helpers.

## Risks
Several comments call out alignment and thread-safety caveats for region poisoning. The file also mixes stable user-facing APIs with lower-level debugging/report hooks such as `__asan_report_error`, which means downstream code can start depending on internals that are not ideal extension points.

## Test/build signals
The macro gating on `__has_feature(address_sanitizer)` / `__SANITIZE_ADDRESS__` is a strong build signal for dual sanitized/unsanitized compilation. The breadth of this header implies ABI compatibility tests matter more than unit logic tests here.
