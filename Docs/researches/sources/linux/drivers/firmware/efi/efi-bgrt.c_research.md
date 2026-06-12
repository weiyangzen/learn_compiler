# Research: sources/linux/drivers/firmware/efi/efi-bgrt.c

## Purpose
This file validates and records the ACPI Boot Graphics Resource Table image used to expose firmware boot graphics. It verifies the BGRT table and backing BMP image, then reserves the image memory so later consumers can safely access it.

## Important APIs/Data Structures
The main API is `efi_bgrt_init(struct acpi_table_header *table)`. Important state is the exported `bgrt_tab` copy and `bgrt_image_size`. The local `struct bmp_header` validates BMP magic and size.

## Control Flow
`efi_bgrt_init()` exits if ACPI is disabled or EFI memory data is unavailable. It validates table length, version, image type, and nonzero image address. It checks that the image address belongs to an expected EFI memory type, maps the BMP header, validates `BM` magic, stores image size, and calls `efi_mem_reserve()`.

## Dependencies
Dependencies include ACPI BGRT definitions, EFI memory map lookup via `efi_mem_type()`, early memory mapping, and EFI memory reservation.

## Integration Points
ACPI table scanning calls this initializer when BGRT is present. Consumers read `bgrt_tab` and `bgrt_image_size` through BGRT support elsewhere in the kernel.

## Risks
Firmware can provide stale or invalid image addresses. Only boot-services data and ACPI reclaim memory are accepted. If validation fails, `bgrt_tab` is cleared to prevent downstream use.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_BGRT`. Runtime signals include no warnings for valid BGRT tables, reservation of BMP image memory, and expected ignore messages for invalid table length, version, image type, address, or BMP magic.
