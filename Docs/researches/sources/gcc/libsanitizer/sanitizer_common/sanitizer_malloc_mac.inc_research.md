# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_malloc_mac.inc

## Purpose
This include file implements Darwin-specific malloc interception and the sanitizer-owned `malloc_zone_t` replacement. It lets a sanitizer runtime replace the system allocator with its own zone while still satisfying libmalloc's zone and introspection contracts.

## Important APIs/data structures
- `sanitizer_malloc_introspection_t`: extends `malloc_introspection_t` with allocator ABI metadata (`allocator_enumeration_version`, allocator pointer, allocator size).
- Public interceptors:
  - allocation entry points such as `malloc`, `free`, `realloc`, `calloc`, `valloc`, `posix_memalign`
  - zone APIs such as `malloc_create_zone`, `malloc_destroy_zone`, `malloc_default_zone`, `malloc_zone_from_ptr`, `malloc_set_zone_name`
- Zone callback implementations:
  - `__sanitizer_mz_size`, `__sanitizer_mz_malloc`, `__sanitizer_mz_calloc`, `__sanitizer_mz_valloc`, `__sanitizer_mz_free`, `__sanitizer_mz_realloc`, `__sanitizer_mz_destroy`, `__sanitizer_mz_memalign`, `__sanitizer_mz_default_zone`
- Initialization functions inside `COMMON_MALLOC_NAMESPACE`:
  - `InitMallocZoneFields`
  - `ReplaceSystemMalloc`
- Support helpers:
  - `DlsymAlloc` bootstrap allocator for pre-initialization allocation
  - `mi_enumerator`, `mi_good_size`, `mi_statistics`, `mi_force_lock`, `mi_force_unlock`

## Control flow
- The top-level interceptors forward all ordinary allocation requests through `COMMON_MALLOC_*` macros supplied by the includer, ensuring the sanitizer's allocator policy remains customizable.
- `malloc_create_zone` clones the global `sanitizer_zone` template into a fresh page-aligned region, marks it read-only, and intentionally does not register it with libmalloc.
- `malloc_zone_from_ptr` first asks the sanitizer zone whether it owns the pointer, then falls back to the real system function if not.
- Zone callbacks provide libmalloc-compatible behavior for clients that operate on zones directly:
  - bootstrap allocation paths use `DlsymAlloc` until the sanitizer allocator is fully initialized,
  - `__sanitizer_mz_realloc` rejects unknown pointers because recovering contents safely is impossible,
  - `__sanitizer_mz_destroy` is intentionally a no-op with a report.
- `InitMallocZoneFields` zero-initializes the zone and introspection structures, fills every supported callback slot, sets allocator ABI versioning, and lets sanitizer-specific code add extra introspection fields through `mi_extra_init`.
- `ReplaceSystemMalloc` finalizes the zone fields and registers the sanitizer zone with `malloc_zone_register`.

## Dependencies
- Darwin allocator APIs: `malloc_zone_t`, `malloc_introspection_t`, `malloc_zone_register`, purgeable-zone interfaces.
- Sanitizer interception and allocator support: `interception.h`, `sanitizer_allocator_dlsym.h`, `sanitizer_mac.h`.
- A large set of includer-supplied macros and optional hooks:
  - `COMMON_MALLOC_ENTER`, `COMMON_MALLOC_MALLOC`, `COMMON_MALLOC_FREE`, `COMMON_MALLOC_FILL_STATS`, and related macros
  - feature switches such as `COMMON_MALLOC_HAS_ZONE_ENUMERATOR` and `COMMON_MALLOC_HAS_EXTRA_INTROSPECTION_INIT`

## Integration points
- This file is not standalone; another sanitizer runtime includes it with allocator-specific macro definitions and a `COMMON_MALLOC_NAMESPACE`.
- It depends on globals defined in `sanitizer_mac.cpp`, especially `sanitizer_zone`, page-size helpers, and default-zone ordering behavior.
- Libmalloc and external tools can inspect the registered zone through the populated `malloc_introspection_t` callbacks.

## Risks
- The code must preserve binary compatibility of `sanitizer_malloc_introspection_t`; comments explicitly forbid field reordering or type changes.
- Zone semantics are only partially implemented. Several callbacks are stubs or `UNIMPLEMENTED`, and purgeable allocations are knowingly unsupported.
- Pre-initialization allocation is delicate; `DlsymAlloc` exists specifically to avoid recursion before the sanitizer allocator is ready.
- Reallocating an unknown pointer is treated as a hard allocator error because copying from an arbitrary zone would be unsafe.

## Test/build signals
- Compile-time static assertions validate feature-macro values for zone enumeration and extra introspection initialization.
- Successful registration of `sanitizer_zone` and correct interception of `malloc`/`free` are the core runtime signals.
- The explicit test hook `__sanitizer_mz_default_zone` exists solely to support validation of zone registration behavior.
