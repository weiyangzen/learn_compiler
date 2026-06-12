# Research: sources/linux/drivers/char/agp/ati-agp.c

## Purpose
This file implements AGP GART support for ATI Radeon IGP-family host chipsets. It handles chipset-specific aperture register selection, multi-level GATT setup, MMIO register programming, memory insertion/removal, and PCI driver lifecycle.

## Important APIs/data structures
- `struct ati_page_map` and `ati_generic_private`: page-table and MMIO state.
- Chipset detection helper `is_r200()`.
- Core callbacks:
  - `ati_fetch_size()`
  - `ati_configure()`
  - `ati_cleanup()`
  - `ati_tlbflush()`
  - `ati_create_gatt_table()`
  - `ati_free_gatt_table()`
  - `ati_insert_memory()` / `ati_remove_memory()`
- `ati_generic_bridge`: bridge callback table.
- PCI lifecycle:
  - `agp_ati_probe()`
  - `agp_ati_remove()`
  - `agp_ati_resume()`

## Control flow
- Probe checks AGP capability, recognizes a supported ATI integrated chipset ID, allocates a bridge, assigns the ATI bridge driver, reads AGP mode, and registers with `agp_add_bridge()`.
- Backend init fetches the current aperture size, allocates page-directory and GATT pages, updates chipset aperture registers, maps GART MMIO space, enables AGP-related control bits, and publishes the GATT base.
- Insert/remove memory walk the two-level GATT layout, ensure entries are empty where required, update entries, and flush the ATI GART cache/TLB.
- Resume re-runs `ati_configure()`.

## Dependencies
- Generic AGP backend helpers.
- x86 page attribute helpers and AGP page mapping helpers (`map_page_into_agp`, `unmap_page_from_agp`).
- PCI config-space and BAR MMIO programming.

## Integration points
- Registers as PCI driver `agpgart-ati`.
- Works with the generic AGPGART backend for bridge allocation and common memory abstractions.

## Risks
- Separate register paths for RS100/RS200/RS250 vs RS300/RS350 make chipset-selection correctness essential.
- The driver manually maps pages into AGP-visible space and manages multi-level GATT structures, which is fragile and hardware-specific.
- The code assumes only MMIO-backed AGP aperture resources and older integrated ATI bridge behavior.

## Test/build signals
- Built with `CONFIG_AGP_ATI`.
- Runtime logs identify the ATI chipset family and successful bridge registration.
- Real validation is correct AGP aperture programming and stable graphics memory binding on ATI IGP hardware, including suspend/resume.
