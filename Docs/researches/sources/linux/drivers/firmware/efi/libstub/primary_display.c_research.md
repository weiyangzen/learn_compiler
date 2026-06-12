# Research: sources/linux/drivers/firmware/efi/libstub/primary_display.c

## Purpose

This file allocates and publishes primary display metadata for the decompressed kernel through a Linux EFI configuration table, primarily for zboot and paths that cannot directly write the kernel's global sysfb state.

## Important APIs/Data Structures

- `primary_display_guid` is `LINUX_EFI_PRIMARY_DISPLAY_TABLE_GUID`.
- `__alloc_primary_display()` allocates `struct sysfb_display_info` from `EFI_ACPI_RECLAIM_MEMORY`, zeroes it, and installs it as a config table.
- `free_primary_display()` removes the config table and frees the pool allocation.

## Control Flow

Allocation creates a persistent reclaim-memory buffer, publishes it through `install_configuration_table()`, and returns it to be filled by graphics setup. Freeing reverses the installation and returns the allocation if the caller abandons the display handoff.

## Dependencies

It depends on EFI boot services, `struct sysfb_display_info`, and the shared GUID definition from Linux EFI headers.

## Integration Points

Common stub code and zboot call `alloc_primary_display()` / `__alloc_primary_display()` before `efi_setup_graphics()`. The main kernel EFI init code can later find this table and copy early display state into sysfb infrastructure.

## Risks

If the table is not removed on failure, stale or partially filled display data may be visible to the kernel. Allocating from the wrong EFI memory type could make the data disappear too early. The direct-symbol path and config-table path must remain compatible.

## Test/Build Signals

Build coverage comes from EFI stub builds with `CONFIG_SYSFB`. Runtime validation includes early efifb/sysfb registration after zboot and absence of a primary-display table when graphics setup fails or is freed.
