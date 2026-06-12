# Research: sources/linux/mm/kasan/report_generic.c

## Purpose
`report_generic.c` supplies generic shadow-memory KASAN report helpers. It interprets shadow byte values into bug types, computes allocation sizes from generic shadow metadata, fetches shadow rows for diagnostics, prints auxiliary allocation stacks, decodes stack-frame metadata, and exports `__asan_report_*_noabort` callbacks used by compiler instrumentation.

## Important APIs and Data Structures
- Address/size helpers: `kasan_find_first_bad_addr()` and `kasan_get_alloc_size()`.
- Mode completion: `kasan_complete_mode_report_info()` fills `bug_type`, `alloc_track`, and `free_track`.
- Metadata/report helpers: `kasan_metadata_fetch_row()`, `kasan_print_aux_stacks()`, and `kasan_print_address_stack_frame()`.
- Compiler ABI exports: `__asan_report_load{1,2,4,8,16}_noabort()`, `__asan_report_store{1,2,4,8,16}_noabort()`, `__asan_report_load_n_noabort()`, and `__asan_report_store_n_noabort()`.
- Key data includes generic shadow constants such as `KASAN_SLAB_REDZONE`, `KASAN_SLAB_FREE`, `KASAN_STACK_LEFT`, `KASAN_ALLOCA_LEFT`, and `KASAN_VMALLOC_INVALID`.

## Control Flow
For access reports, `kasan_find_first_bad_addr()` walks granule-sized shadow bytes until it finds a nonzero poisoned shadow byte. `get_bug_type()` first detects wrapped access ranges, then distinguishes metadata-backed addresses from wild addresses. Metadata-backed bugs are classified by `get_shadow_bug_type()` using the relevant shadow byte; non-metadata addresses become null pointer, user-memory, or wild-memory accesses.

When slab object data is present, `kasan_complete_mode_report_info()` copies allocation metadata and, when the object's first shadow byte marks `KASAN_SLAB_FREE_META`, copies free metadata. Stack reports under `CONFIG_KASAN_STACK` parse the compiler frame descriptor, locate the current stack frame by scanning shadow bytes for `KASAN_STACK_LEFT`, validate the frame marker, and print object ranges in that frame.

## Dependencies
This file depends on the generic KASAN shadow layout, slab KASAN metadata helpers, stack depot, stack frame descriptors emitted by compiler stack instrumentation, task stack helpers, exported `kasan_report()` from common reporting, and shadow constants from `kasan.h`.

## Integration Points
- Common reporting in `report.c` calls this file's mode hooks to complete `struct kasan_report_info`.
- Compiler-inserted ASAN calls are resolved by the exported `__asan_report_*_noabort` symbols.
- Slab metadata producers populate allocation/free tracks consumed here.
- Stack instrumentation provides frame descriptors decoded by `kasan_print_address_stack_frame()`.

## Risks
- Shadow byte interpretation is central to report accuracy; adding new poison values requires updating `get_shadow_bug_type()`.
- `kasan_get_alloc_size()` returns 0 for freed objects when metadata cannot reconstruct size, causing common code to fall back to cache object size.
- Stack descriptor parsing uses fixed token buffers; unexpectedly long compiler-generated descriptors produce internal errors and incomplete stack-object reporting.
- The code intentionally treats some races as possible `out-of-bounds`; overly strict classification could hide data races in report interpretation.

## Test/Build Signals
- Build with `CONFIG_KASAN_GENERIC` and `CONFIG_KASAN_STACK` to cover shadow classification and stack-frame decoding.
- KASAN tests should validate slab out-of-bounds, slab use-after-free, alloca/stack/global/vmalloc classifications, and compiler ABI report symbols.
- Stack reports should show frame offsets and object ranges for current-task stack bugs.
