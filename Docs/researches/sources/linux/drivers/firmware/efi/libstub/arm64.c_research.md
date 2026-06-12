# Research: sources/linux/drivers/firmware/efi/libstub/arm64.c

## Purpose
This file provides ARM64 EFI stub platform policy: deciding whether to avoid `SetVirtualAddressMap()`, checking page-granule CPU support, synchronizing caches for loaded images, remapping image permissions, and entering the kernel.

## Important APIs/Data Structures
Key APIs are `check_platform_features()`, `efi_cache_sync_image()`, weak `primary_entry_offset()`, and `efi_enter_kernel()`. `system_needs_vamap()` inspects SMBIOS type 4 processor records for known Ampere systems that require virtual address map setup.

## Control Flow
`check_platform_features()` enables `efi_novamap` when 1:1 runtime mappings are sufficient and no workaround is required, then validates CPU translation-granule support for 16K/64K page kernels. `efi_cache_sync_image()` performs D-cache and I-cache maintenance as needed and calls `efi_remap_image()`. `efi_enter_kernel()` adds the primary-entry offset and jumps with the FDT address.

## Dependencies
Dependencies include ARM64 system registers, SMBIOS access in the stub, EFI remap helpers, cache maintenance assembly, page-size config, and generic stub headers.

## Integration Points
Generic EFI stub code invokes platform feature checks before continuing boot. ARM64 image loading uses cache sync and final entry helpers. The `efi_novamap` decision affects later runtime mapping setup in the main kernel.

## Risks
Known firmware quirks require SMBIOS-based detection to avoid runtime crashes. Page-granule detection must reject unsupported CPU/kernel combinations. Cache maintenance must cover code size correctly before remapping executable permissions.

## Test/Build Signals
Build is selected by `CONFIG_ARM64`. Runtime signals include successful boots on 4K, 16K, and 64K kernels when supported, rejection logs for unsupported granules, and workaround logs on affected Ampere systems.
