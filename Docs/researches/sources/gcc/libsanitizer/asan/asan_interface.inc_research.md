# Research: sources/gcc/libsanitizer/asan/asan_interface.inc

## Purpose
Enumerates the exported ASan runtime interface in a macro-driven list. The same list can be re-included with different `INTERFACE_FUNCTION`/`INTERFACE_WEAK_FUNCTION` definitions to generate symbol tables, export lists, or consistency checks without duplicating function names manually.

## Important APIs/data structures
- Core lifecycle/API entries: `__asan_init`, `__asan_handle_no_return`, `__asan_handle_vfork`, `__asan_version_mismatch_check_v8`.
- Memory access/reporting entries: `__asan_load*`, `__asan_store*`, `__asan_report_*`, `__asan_report_error`.
- Shadow/poisoning entries: `__asan_poison_memory_region`, `__asan_unpoison_memory_region`, `__asan_region_is_poisoned`, `__asan_set_shadow_*`.
- Global registration and diagnostics entries: `__asan_register_globals`, `__asan_register_image_globals`, `__asan_describe_address`, `__asan_get_report_*`.
- Weak hooks: `__asan_default_options`, `__asan_default_suppressions`, `__asan_on_error`.

## Control flow
There is no runtime control flow inside this file. Instead, build-time control flow comes from repeated inclusion by generator code that defines the `INTERFACE_*` macros differently. The ordering is meaningful as an authoritative list of public/runtime-visible ASan entry points.

## Dependencies
- Depends on whatever includer defines `INTERFACE_FUNCTION` and related macros.
- Symbol names correspond to implementations spread across `asan_poisoning.cpp`, `asan_report.cpp`, allocator code, stack code, and runtime init files.

## Integration points
- Serves as the contract between compiler-instrumented code and the runtime.
- Aligns with declarations in `asan_interface_internal.h`.
- Likely consumed by export-map generation or platform-specific symbol visibility machinery elsewhere in libsanitizer.

## Risks
- Missing or stale entries create ABI skew between declared/runtime-exported symbols and actual implementations.
- The versioned mismatch symbol (`__asan_version_mismatch_check_v8`) makes interface drift visible at link/load time, so edits here are ABI-sensitive.

## Test/build signals
- Link-time failures in instrumented binaries are a strong signal that this list and the runtime implementation diverged.
- The file’s macro-list design is a maintenance signal: interface changes should be centralized here instead of duplicated across export mechanisms.
