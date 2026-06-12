# Research: sources/llvm-project/compiler-rt/include/sanitizer/asan_interface.h

## Purpose
This public AddressSanitizer interface header exposes APIs for manual poisoning, error-report inspection, allocation stack queries, shadow mapping, death/error callbacks, fake stack inspection, and other ASan runtime controls.

## Important APIs/Data Structures
Important APIs include `__asan_poison_memory_region`, `__asan_unpoison_memory_region`, `ASAN_POISON_MEMORY_REGION`, `ASAN_UNPOISON_MEMORY_REGION`, `__asan_address_is_poisoned`, `__asan_region_is_poisoned`, `__asan_describe_address`, report accessors such as `__asan_get_report_pc` and `__asan_get_report_address`, source/destination/deallocation report helpers, `__asan_locate_address`, allocation/free stack getters, `__asan_get_shadow_mapping`, `__asan_report_error`, callback setters, `__asan_default_options`, fake-stack helpers, `__asan_handle_no_return`, `__asan_update_allocation_context`, and fake-stack suppression controls.

## Control Flow
Declarations are exposed as a C ABI. The region macros call poisoning APIs only when ASan feature macros indicate the interface is available; otherwise they compile to argument-consuming no-ops. Report accessors are intended to be called during or after ASan error reporting when a report is present.

## Dependencies
It includes `<stddef.h>` and uses sanitizer calling convention macros. Implementations are provided by the ASan runtime and depend on ASan instrumentation being linked into the program.

## Integration Points
Instrumented applications, tests, and libraries include this header to cooperate with ASan. Manual poisoning is used by custom allocators and containers, while report callbacks integrate ASan diagnostics with host applications.

## Risks
Incorrect poisoning/unpoisoning can create false positives or hide real bugs. Report accessors are meaningful only in ASan report context. Fake stack and shadow mapping APIs expose runtime internals and can be sensitive to ASan mode and platform.

## Test/Build Signals
Signals include successful compilation with and without ASan feature macros, runtime tests for poisoning and unpoisoning behavior, callback invocation tests, and allocation stack/report accessor tests under ASan.
