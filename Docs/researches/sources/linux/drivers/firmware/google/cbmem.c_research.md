# Research: sources/linux/drivers/firmware/google/cbmem.c

## Purpose
Exports coreboot CBMEM entries through sysfs so userspace can inspect or modify firmware-provided memory regions.

## Important APIs/data structures
`cbmem_entry` stores a remapped memory buffer and size. Sysfs exposes read-only `address` and `size` attributes plus admin read-write binary `mem`.

## Control flow
The coreboot bus matches `LB_TAG_CBMEM_ENTRY`. Probe allocates driver data, remaps the CBMEM physical address with `devm_memremap()`, stores the entry size, and relies on device groups to expose attributes.

## Dependencies
Uses the custom coreboot bus/header, sysfs binary attributes, device-managed memory, and memory_read_from_buffer.

## Integration points
Binds to devices created by `coreboot_table.c`. Userspace sees entries under `/sys/bus/coreboot/devices/cbmem-<id>/`.

## Risks
The binary attribute allows admin writes directly into remapped firmware memory. Bounds checks in `mem_write()` protect the remap but not semantic correctness of modified CBMEM content.

## Test/build signals
Built with `CONFIG_GOOGLE_CBMEM`. Runtime signals include `cbmem-<id>` coreboot devices with `address`, `size`, and `mem` files.
