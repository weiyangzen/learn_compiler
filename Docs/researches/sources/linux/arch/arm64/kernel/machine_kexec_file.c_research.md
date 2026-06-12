# Research: sources/linux/arch/arm64/kernel/machine_kexec_file.c

## Purpose
Provides arm64-specific helpers for `kexec_file_load()`, primarily additional segment placement and cleanup around the `Image` loader.

## Important APIs/Data Structures
The key exported pieces are `kexec_file_loaders[]`, `arch_kimage_file_post_load_cleanup()`, and `load_other_segments()`. For crash kernels it also uses `prepare_elf_headers()` to build crashdump headers.

## Control Flow
`load_other_segments()` records the original segment count, optionally builds and loads ELF crash headers, optionally places an initrd within the architecture-required window relative to the kernel, creates and packs a replacement FDT with `of_kexec_alloc_and_setup_fdt()`, and places that DTB with 2 MB alignment. On any failure it rolls back `nr_segments` and frees the temporary DTB.

## Dependencies
Depends on generic kexec buffer placement, OF/FDT helpers, crashdump header creation, dm-crypt crash-key loading, and `kexec_image_post_load_cleanup_default()`. Crash behavior is gated by `CONFIG_CRASH_DUMP`.

## Integration Points
This file is tightly paired with `kexec_image.c`: the `Image` loader chooses the kernel segment and this file adds the architecture-specific companion segments and cleanup behavior.

## Risks
Segment rollback is important because the kernel placement loop in `kexec_image.c` will retry. Incorrect initrd window calculations or DTB placement constraints can make images boot intermittently depending on memory topology. Crash-header allocation also needs explicit cleanup on failure.

## Test/Build Signals
Debug output logs loaded ELF headers, initrd, and DTB addresses. Build signals include the `kexec_file_loaders[]` table and crash-only code blocks.
