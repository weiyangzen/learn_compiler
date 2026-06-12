# Research: sources/gcc/libsanitizer/asan/asan_poisoning.cpp

## Purpose
Implements ASan’s shadow poisoning and unpoisoning logic, user-facing poison APIs, container annotation helpers, stack-use-after-scope marking, array-cookie poisoning, and small helper accessors used by other sanitizers. This file is where shadow bytes actually get written and interpreted for many runtime features.

## Important APIs/data structures
- Poison history support: `PoisonRecord`, `AddPoisonRecord`, `FindPoisonRecord`, `AcquirePoisonRecords`, `ReleasePoisonRecords`.
- Global poisoning controls: `SetCanPoisonMemory`, `CanPoisonMemory`, `PoisonShadow`, `PoisonShadowPartialRightRedzone`.
- User APIs: `__asan_poison_memory_region`, `__asan_unpoison_memory_region`, `__asan_address_is_poisoned`, `__asan_region_is_poisoned`.
- Stack/object helpers: `__asan_poison_stack_memory`, `__asan_unpoison_stack_memory`, `__asan_poison_cxx_array_cookie`, `__asan_load_cxx_array_cookie`, `__asan_poison_intra_object_redzone`.
- Container annotation APIs: `__sanitizer_annotate_contiguous_container`, `__sanitizer_annotate_double_ended_contiguous_container`, `__sanitizer_copy_contiguous_container_annotations`, verification/find-bad-address helpers.
- Unaligned access helpers: `__sanitizer_unaligned_load*`, `__sanitizer_unaligned_store*`.

## Control flow
Low-level shadow writes go through `PoisonShadow` or `PoisonShadowPartialRightRedzone`, both guarded by `CanPoisonMemory` and mapping/alignment checks. User poison APIs record optional history, then conservatively update shadow bytes while preserving the partial-granule invariants documented in comments. `__asan_region_is_poisoned` combines a fast shadow-zero scan with a slow byte-by-byte search for the first poisoned address. Stack poisoning uses a simplified aligned helper for use-after-scope handling. Container annotation functions validate parameters, normalize misaligned edges with `FixUnalignedStorage`, then poison or unpoison relevant granules to track logical container bounds inside allocated storage. Copy/verify helpers preserve or inspect those annotations across relocation operations.

## Dependencies
- `asan_poisoning.h`, reporting, stack tracing, sanitizer atomics, flags, stack depot, ring buffer, and libc helpers.
- `asan_mapping.h` for all shadow translations.
- `asan_report.cpp` for parameter and access error reporting.

## Integration points
- Central implementation behind many interface entries declared in `asan_interface_internal.h` and `asan_interface.inc`.
- Used by interceptors, allocator code, compiler-generated stack instrumentation, and LSan (`WordIsPoisoned`).
- Container annotation APIs are integration points for standard-library containers and similar user code.

## Risks
- Shadow updates must preserve ASan’s partial-granule invariants; mistakes here create silent false positives or false negatives everywhere.
- Container annotation logic is intentionally complex and edge-case heavy, especially for overlapping copies and misaligned storage.
- Poison history is optional and bounded; investigative tooling may miss older events once the ring buffer wraps.

## Test/build signals
- The file exposes many public runtime entry points, so integration tests for user poisoning, stack scope poisoning, and container annotations all exercise it.
- Verbose logging around poison/unpoison operations offers runtime observability when debugging shadow-state transitions.
