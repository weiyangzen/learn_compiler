# Research: sources/linux/drivers/firmware/efi/libstub/kaslr.c

## Purpose

This file implements physical kernel placement support for EFI stub KASLR. It obtains firmware randomness, detects fixed loader placement, validates existing image coverage, and relocates the kernel either randomly or to a safe aligned allocation.

## Important APIs/Data Structures

- `efi_kaslr_get_phys_seed()` returns a 32-bit EFI RNG seed unless KASLR is disabled or the loader marks placement fixed with `LINUX_EFI_LOADED_IMAGE_FIXED_GUID`.
- `check_image_region()` verifies that the in-place image and BSS fit within one EFI memory descriptor.
- `efi_kaslr_relocate_kernel()` chooses random allocation via `efi_random_alloc()` or aligned fallback via `efi_allocate_pages_aligned()`, copies the image, flushes I-cache, and remaps code/data permissions.
- It uses architecture `efi_get_kimg_min_align()` and `efi_icache_sync()` hooks.

## Control Flow

The seed helper honors `CONFIG_RANDOMIZE_BASE`, `efi_nokaslr`, and fixed-placement protocol state before using `EFI_RNG_PROTOCOL`. Relocation first tries a random slot when a nonzero seed is available. If that fails, it may run in place when alignment and memory coverage are acceptable; otherwise it allocates aligned loader-code memory, copies only initialized kernel bytes, updates `image_addr`, synchronizes instruction cache, and applies memory attributes.

## Dependencies

It depends on RNG support in `random.c`, memory-map access, random allocation, aligned page allocation, image-remapping support, and architecture-specific kernel alignment/cache hooks.

## Integration Points

RISC-V and other architecture stubs call this from `handle_kernel_image()`. The x86 decompressor uses a separate but similar random allocation flow. The fixed-placement protocol provides an integration point for bootloaders that have already chosen a valid image address.

## Risks

Incorrect size distinctions between file size, initialized size, and memory size can corrupt BSS or copy too little data. Running in place is only safe if the firmware allocated the whole image/BSS range. RNG failure disables KASLR by design, reducing hardening but preserving boot. Memory attribute changes may fail on firmware without the relevant protocol.

## Test/Build Signals

Build signals require `CONFIG_RANDOMIZE_BASE` and architecture stubs to provide alignment hooks. Runtime signals include logs for disabled KASLR, unavailable RNG, fixed loader placement, relocation failures, and successful randomized physical placement visible through boot diagnostics.
