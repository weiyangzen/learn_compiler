# Research: sources/linux/mm/kasan/kasan.h

## Purpose
`kasan.h` is the private KASAN runtime header. It defines mode-specific constants, metadata structures, tag helpers, report contracts, compiler ABI declarations, and internal function prototypes shared across KASAN implementation files.

## Important APIs and Data Structures
Key data structures include `struct kasan_track`, `struct kasan_report_info`, `struct kasan_source_location`, `struct kasan_global`, generic-mode `struct kasan_alloc_meta` and `struct kasan_free_meta`, `struct qlist_node`, and tag-mode `struct kasan_stack_ring`. It defines KASAN shadow/tag values such as `KASAN_PAGE_FREE`, `KASAN_SLAB_REDZONE`, `KASAN_SLAB_FREE`, `KASAN_GLOBAL_REDZONE`, stack redzone values, `KASAN_GRANULE_SIZE`, and `KASAN_MEMORY_PER_SHADOW_PAGE`. It declares compiler hooks for `__asan_*`, `__hwasan_*`, memory intrinsics, and `kasan_tag_mismatch()`.

## Control Flow
The header selects inline behavior by Kconfig. Generic KASAN requires per-object metadata and quarantine; tag modes use stack rings and tags. Hardware-tag mode routes `kasan_poison()`, `kasan_unpoison()`, and `kasan_byte_accessible()` directly to architecture tag primitives. Non-hardware modes declare out-of-line shadow poison helpers. Sampling, vmalloc enablement, async/sync fault possibility, stack collection, and test helpers are all resolved through static keys or inline stubs.

## Dependencies
It depends on public KASAN headers, KASAN tag definitions, KFENCE, stack depot, static keys, optional MTE architecture support, and slab internals for hardware tags. Many declarations are implemented by the listed KASAN source files: `common.c`, `generic.c`, `hw_tags.c`, `init.c`, and `quarantine.c`.

## Integration Points
All KASAN runtime C files include this header. Compiler-generated ASan/HWASan code links against the declared symbols. KUnit tests use the test-only declarations for suite control, Rust UAF glue, multi-shot state, async fault forcing, and write-only status.

## Risks
Several definitions are compiler ABI and must not change layout or values without matching compiler/runtime changes. Inline stubs must preserve behavior across generic, software tag, hardware tag, and non-feature builds. Incorrect tag or shadow values can make reports misleading or disable checks. The generic metadata layout is tied to quarantine and slab cache sizing.

## Test and Build Signals
Build coverage spans `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN_STACK`, `CONFIG_KASAN_VMALLOC`, `CONFIG_KASAN_KUNIT_TEST`, and `CONFIG_RUST`. Linkage of compiler-emitted `__asan_*`/`__hwasan_*` symbols and KUnit tests are the strongest validation signals.
