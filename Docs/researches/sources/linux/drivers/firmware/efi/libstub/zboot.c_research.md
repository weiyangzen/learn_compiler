# Research: sources/linux/drivers/firmware/efi/libstub/zboot.c

## Purpose

This file is the compression-agnostic EFI zboot entry point. It handles command-line parsing, selects an output address for the decompressed kernel, invokes the configured decompressor, and then runs the normal common EFI stub flow on the decompressed image.

## Important APIs/Data Structures

- `alloc_preferred_address()` tries `EFI_KIMG_PREFERRED_ADDRESS` when defined.
- Weak `efi_cache_sync_image()` lets architectures provide executable cache maintenance.
- `alloc_primary_display()` delegates to config-table display allocation for zboot.
- `efi_zboot_entry()` is the EFI application entry point.
- It calls decompressor hooks `efi_zboot_decompress_init()` and `efi_zboot_decompress()`.

## Control Flow

The entry stores the system table, obtains the loaded image protocol, converts and parses the command line, initializes decompression to learn output size, tries a preferred address, otherwise chooses a randomized or low allocation depending on KASLR/RNG state, decompresses the image, calls `efi_stub_common()` with the decompressed base, frees the image allocation if control returns, and returns the EFI status.

## Dependencies

It depends on EFI loaded-image protocol, common command-line and stub helpers, random allocation, RNG, architecture alignment hook, decompressor implementation selected by build, and primary-display table support.

## Integration Points

zboot is a wrapper around the normal EFI stub: after decompression, integration proceeds through `efi_stub_common()`, including graphics, initrd, random seed, TPM log, and architecture boot. The original loaded image still supplies command line and device handle context.

## Risks

If decompression succeeds and `efi_stub_common()` enters the kernel, the later `efi_free()` is not reached; if it returns on error, the allocation is freed. RNG failure disables random placement. Preferred-address allocation must not conflict with firmware memory ownership. The decompressed image must be cache-synchronized before execution.

## Test/Build Signals

Build signals include zboot configurations with gzip or zstd decompressor hooks. Runtime validation includes booting compressed EFI images, KASLR/no-KASLR placement, preferred-address behavior, command-line parsing, and graceful decompression/allocation failures.
