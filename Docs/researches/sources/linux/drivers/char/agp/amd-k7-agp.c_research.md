# Research: sources/linux/drivers/char/agp/amd-k7-agp.c

## Purpose
This file implements AGP GART support for AMD K7-era chipsets such as Irongate, 761, and 762. It provides a two-level GATT layout, MMIO register programming, chipset errata handling, and PCI probe/remove/resume paths.

## Important APIs/data structures
- `struct amd_page_map` and `amd_irongate_private`: page-map and MMIO state for the multi-level GATT.
- GATT management:
  - `amd_create_page_map()`
  - `amd_create_gatt_pages()`
  - `amd_create_gatt_table()`
  - `amd_free_gatt_table()`
- Runtime callbacks:
  - `amd_irongate_fetch_size()`
  - `amd_irongate_configure()`
  - `amd_irongate_cleanup()`
  - `amd_irongate_tlbflush()`
  - `amd_insert_memory()` / `amd_remove_memory()`
- Probe/remove/resume:
  - `agp_amdk7_probe()`
  - `agp_amdk7_remove()`
  - `agp_amdk7_resume()`

## Control flow
- Probe verifies AGP capability, chooses the chipset name from the matched PCI ID, allocates a bridge, assigns the Irongate driver, applies device-specific errata flags, reads AGP mode, and registers with `agp_add_bridge()`.
- Backend init later asks the driver to fetch the aperture size, allocate the level-2 GATT structure, map MMIO registers, and enable GART translation.
- Memory insert/remove walks the indirect page-directory layout, validates emptiness, writes or restores entries, and flushes the TLB.
- Resume simply re-runs the configure callback.

## Dependencies
- Generic AGP backend and memory helpers.
- x86 page attribute manipulation via `set_memory_uc()` and `set_memory_wb()`.
- PCI BAR MMIO mapping for GART control registers.

## Integration points
- Registers as PCI driver `agpgart-amdk7`.
- Depends on `backend.c` for bridge allocation and generic scratch-page/key-list setup.
- Errata flags influence generic AGP enable behavior for attached graphics devices.

## Risks
- The level-2 GATT code is hardware-specific and manually manages page attributes and postings; bugs here can corrupt translations.
- Probe includes chipset errata workarounds keyed to specific device/revision combinations, so regression risk is high for legacy hardware support.
- The private MMIO register mapping is global state, making multi-bridge assumptions fragile even if hardware rarely exposes more than one matching bridge.

## Test/build signals
- Built with `CONFIG_AGP_AMD`.
- Runtime signals include chipset-name logs and stable resume behavior.
- Real validation requires successful AGP memory binding and lack of lockups on affected AMD K7 systems, especially errata-covered combinations.
