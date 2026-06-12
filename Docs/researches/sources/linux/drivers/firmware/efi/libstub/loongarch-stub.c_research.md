# Research: sources/linux/drivers/firmware/efi/libstub/loongarch-stub.c

## Purpose

This file is the LoongArch EFI PE/stub image relocation helper. It relocates the kernel image into a usable physical range and computes the architecture-specific kernel entry address for the relocated image.

## Important APIs/Data Structures

- External linker symbols `kernel_asize`, `kernel_fsize`, and `kernel_entry` describe the LoongArch kernel image.
- `efi_relocate_kernel()` allocates at `EFI_KIMG_PREFERRED_ADDRESS` when possible or falls back to low aligned allocation, then copies the image.
- `handle_kernel_image()` sets `image_addr` and `image_size` after relocation.
- `kernel_entry_address()` converts the original `kernel_entry` symbol offset to the relocated base.

## Control Flow

The relocation helper validates sizes, tries exact preferred-address allocation as `EFI_LOADER_DATA`, falls back to `efi_low_alloc_above()`, copies `kernel_fsize` bytes into an allocation sized for `kernel_asize`, performs cache sync, and updates the caller's image address. `handle_kernel_image()` derives the source from the EFI loaded image base and reports the relocated address and allocation size.

## Dependencies

It depends on LoongArch EFI/address-space headers, common memory allocation helpers, linker-provided kernel size symbols, and `efi_cache_sync_image()` from `loongarch.c`.

## Integration Points

This file plugs into the generic `handle_kernel_image()` contract declared in `efistub.h`; the generic entry path uses the returned image address later in `efi_boot_kernel()`. The entry calculation matches the relocated physical image layout expected by LoongArch kernel startup.

## Risks

Preferred-address allocation can fail due to firmware placement, making low allocation correctness important. The code copies file size but reports allocation size, so symbol accuracy is critical. Entry offset arithmetic assumes the PE-loaded base and linker symbols describe the same image layout.

## Test/Build Signals

Build signals include LoongArch EFI stub linking with the external kernel symbols. Runtime validation is a successful EFI boot on LoongArch, with failures usually appearing as allocation errors, cache coherency issues, or jumps to a bad entry address.
