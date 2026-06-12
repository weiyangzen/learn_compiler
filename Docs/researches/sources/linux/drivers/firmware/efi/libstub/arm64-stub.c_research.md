# Research: sources/linux/drivers/firmware/efi/libstub/arm64-stub.c

## Purpose
This file supplies ARM64 EFI stub hooks for locating, sizing, optionally relocating, and entering the kernel image when the stub is linked into the kernel image.

## Important APIs/Data Structures
Key APIs are `handle_kernel_image()`, `primary_entry_offset()`, and `efi_icache_sync()`. It uses linker symbols `_text`, `_edata`, `_end`, `__inittext_end`, the ARM64 segment alignment constant, and KASLR relocation helpers.

## Control Flow
`handle_kernel_image()` verifies the firmware-reported image base, warns on segment misalignment, computes kernel size, code size, and memory size, sets image/reserve outputs, then calls `efi_kaslr_relocate_kernel()` with a physical seed. `primary_entry_offset()` returns the real text entry offset instead of relying on a PE/COFF header. `efi_icache_sync()` cleans/invalidates instruction cache state.

## Dependencies
Dependencies include ARM64 EFI headers, memory/section linker symbols, KASLR helpers, cache maintenance, and generic EFI stub entry code.

## Integration Points
`efi-stub-entry.c` calls `handle_kernel_image()`. `arm64.c` calls weak/overridden `primary_entry_offset()` when entering the kernel. The libstub Makefile prefixes symbols/sections for ARM64 stub linkage.

## Risks
Firmware may report a bogus `image_base`; this code corrects it but logs a firmware bug. Alignment issues can still affect boot reliability. KASLR relocation must preserve executable code and reserved memory boundaries.

## Test/Build Signals
Build is selected by `CONFIG_ARM64`. Runtime signals include successful EFI boot with and without KASLR relocation, no bogus-image-base warnings on compliant firmware, and correct branch to `primary_entry`.
