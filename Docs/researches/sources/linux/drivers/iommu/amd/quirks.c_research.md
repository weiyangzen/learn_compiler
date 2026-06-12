# Research: sources/linux/drivers/iommu/amd/quirks.c

## Purpose

This file applies DMI-based AMD IVRS quirks for systems whose firmware reports problematic IOAPIC mappings. It adds special IOAPIC device mappings for known machines so AMD IOMMU initialization can use corrected device IDs.

## Important APIs/Data Structures

- `struct ivrs_quirk_entry` stores an IOAPIC ID and replacement device ID.
- `ivrs_ioapic_quirks` contains per-system arrays for Dell Inspiron 7375, Dell Latitude 5495, Acer Aspire A315-41 through the Latitude workaround, and Lenovo ideapad 330S-15ARR.
- `ivrs_quirks` is a DMI system table with callbacks and `driver_data` pointing at the matching quirk entries.
- `ivrs_ioapic_quirk_cb()` iterates quirk entries and calls `add_special_device(IVHD_SPECIAL_IOAPIC, ...)`.
- `amd_iommu_apply_ivrs_quirks()` invokes `dmi_check_system()`.

## Control Flow

When called during initialization, `amd_iommu_apply_ivrs_quirks()` asks the DMI core to match the local machine against `ivrs_quirks`. A match runs `ivrs_ioapic_quirk_cb()`, which walks the associated quirk-entry array until the zero terminator and registers each special IOAPIC mapping with AMD IVHD handling.

## Dependencies

The file is compiled only under `CONFIG_DMI`. It depends on `linux/dmi.h` and local AMD IOMMU declarations for `add_special_device()`. It uses `__initconst` and `__init` annotations because the data and callbacks are initialization-only.

## Integration Points

The quirk entry point is consumed by AMD IOMMU initialization code outside this file. Its output feeds the same special-device mapping infrastructure used while parsing IVRS/IVHD data, affecting IOAPIC remapping identity before runtime device management begins.

## Risks

The table is intentionally narrow; incorrect DMI strings would skip required workarounds, while overly broad matches could apply IOAPIC device IDs to the wrong platform. The callback casts `devid` storage to `u32 *` for `add_special_device()`, so the ABI expectation of that helper matters. Systems without `CONFIG_DMI` receive no fallback from this file.

## Test/Build Signals

Build with and without `CONFIG_DMI` to confirm the file either provides the quirk function or disappears cleanly. Runtime validation requires affected hardware or DMI spoofing: matching systems should call `add_special_device()` for the listed IOAPIC IDs before AMD IOMMU uses IVRS data.
