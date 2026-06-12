# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_interface_test.cpp

## Purpose
This GTest file exercises ASan's public allocator and poisoning interfaces. It verifies allocation statistics, ownership queries, death callbacks, manual poisoning/unpoisoning, global redzones, poisoned-region queries, and no-return handling.

## Important APIs/Data Structures
It uses public functions from `<sanitizer/allocator_interface.h>` and `<sanitizer/asan_interface.h>`, including `__sanitizer_get_estimated_allocated_size`, `__sanitizer_get_allocated_size`, `__sanitizer_get_ownership`, `__asan_set_death_callback`, `__asan_poison_memory_region`, `__asan_unpoison_memory_region`, `__asan_region_is_poisoned`, and `__asan_handle_no_return`.

## Control Flow
Tests allocate/free memory, query allocator state, spawn worker threads for statistics stress, intentionally double-free in death tests, manually poison ranges, then assert ASan reports or permits access as expected. Stress helpers model shadow byte validity and compare it against runtime behavior.

## Dependencies
It depends on GTest death tests, pthread helpers from `asan_test_utils.h`, ASan public runtime interfaces, and sanitizer internal definitions for attributes/macros.

## Integration Points
It is in `ASAN_INST_TEST_SOURCES`, so it validates the runtime from code compiled with ASan instrumentation. It also checks public APIs consumed by external users.

## Risks
Allocator statistics can be platform- and configuration-sensitive. Death-test text is tied to report wording. Manual poisoning tests are sensitive to ASan granularity and shadow layout semantics.

## Test/Build Signals
Passing `AddressSanitizerInterface.*` tests in the instrumented ASan unit-test binary is the main signal; disabled stress tests document heavier manual checks.
