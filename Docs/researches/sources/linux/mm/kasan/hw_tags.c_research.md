# Research: sources/linux/mm/kasan/hw_tags.c

## Purpose
`hw_tags.c` implements hardware tag-based KASAN runtime setup and vmalloc handling, primarily for MTE-capable systems. It parses boot parameters, enables tag checks on CPUs, controls sync/async/asymmetric modes, handles page-allocation sampling, and provides KUnit-visible hardware tag helpers.

## Important APIs and Data Structures
Important state includes `enum kasan_arg`, `enum kasan_arg_mode`, `enum kasan_arg_vmalloc`, exported `enum kasan_mode kasan_mode`, `kasan_flag_vmalloc`, `kasan_flag_write_only`, `kasan_page_alloc_sample`, `kasan_page_alloc_sample_order`, and per-CPU `kasan_page_alloc_skip`. Entry points are `kasan_init_hw_tags_cpu()`, `kasan_init_hw_tags()`, `__kasan_unpoison_vmalloc()`, `__kasan_poison_vmalloc()`, and `kasan_enable_hw_tags()`.

## Control Flow
Early parameters parse `kasan=`, `kasan.mode=`, `kasan.vmalloc=`, `kasan.write_only=`, `kasan.page_alloc.sample=`, and `kasan.page_alloc.sample.order=`. Boot initialization exits if hardware lacks MTE support or KASAN is disabled, applies mode/vmalloc arguments, initializes tag infrastructure, enables KASAN, and prints the active mode. Per-CPU initialization enables hardware tag checks unless disabled. Vmalloc unpoisoning only tags normal `VM_ALLOC` mappings, chooses or preserves a tag, unpoisons the requested range, poisons the in-page redzone, and stores page tags for page-address access.

## Dependencies
The file depends on architecture hooks wrapped in `kasan.h`: MTE capability, tag-check enable modes, random tag generation, memory tag setting, async fault forcing, and optional write-only support. It uses static keys, vmalloc metadata, page tags, KUnit visibility helpers, and KASAN common tag initialization.

## Integration Points
Architecture KASAN init code calls `kasan_init_hw_tags()` and CPU bring-up calls `kasan_init_hw_tags_cpu()`. Vmalloc code calls `__kasan_unpoison_vmalloc()` through common KASAN hooks. KUnit tests use exported-if-KUnit helpers `kasan_force_async_fault()` and `kasan_write_only_enabled()`.

## Risks
Incorrect mode selection can leave tag checks disabled or mismatched across CPUs. Vmalloc tagging is intentionally limited to normal `VM_ALLOC` mappings; extending it incorrectly could tag aliases or executable mappings that cannot tolerate tagged instruction pointers. Write-only mode depends on all CPUs supporting the feature. Sampling parameters must avoid zero or unbounded intervals.

## Test and Build Signals
This file builds with `CONFIG_KASAN_HW_TAGS`. Runtime boot logs include `KernelAddressSanitizer initialized (hw-tags, mode=..., vmalloc=..., stacktrace=..., write_only=...)`. KUnit coverage includes HW tag mode, vmalloc tags, match-all tag behavior, async fault forcing, and write-only read-skipping behavior.
