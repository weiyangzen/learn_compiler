# Research: sources/linux/drivers/char/agp/efficeon-agp.c

## Purpose
This file implements AGP support for Transmeta Efficeon integrated northbridges. It uses an Efficeon-specific two-level GATT structure programmed through the `ATTPAGE` register and relies on explicit cache-line flushes after page-table updates.

## Important APIs/data structures
- `efficeon_private.l1_table`: first-level directory storage for up to 64 PDE pages.
- Core callbacks:
  - `efficeon_fetch_size()`
  - `efficeon_configure()`
  - `efficeon_cleanup()`
  - `efficeon_tlbflush()`
  - `efficeon_create_gatt_table()`
  - `efficeon_free_gatt_table()`
  - `efficeon_insert_memory()` / `efficeon_remove_memory()`
- `efficeon_driver`: AGP bridge callback table.
- PCI lifecycle:
  - `agp_efficeon_probe()`
  - `agp_efficeon_remove()`
  - `agp_efficeon_resume()`

## Control flow
- Probe verifies AGP capability and the Efficeon device ID, enables the PCI device, repairs an unset resource 0 if necessary, reads AGP mode, allocates/registers the bridge, and hands off to backend initialization.
- Backend configuration programs aperture size, GART aperture base, AGP control bits, and chipset status registers.
- GATT creation allocates zeroed second-level tables, flushes them with `clflush`, and loads each PDE through `EFFICEON_ATTPAGE`.
- Insert/remove memory write individual PTEs in the second-level tables and flush affected cache lines before issuing a TLB flush.
- Resume re-applies the configure callback.

## Dependencies
- Generic AGP backend helpers.
- `intel-agp.h` register definitions reused because Efficeon control interfaces resemble Intel 440BX-style registers.
- CPU `clflush` sizing derived from `cpuid_ebx(1)`.

## Integration points
- Registers as PCI driver `agpgart-efficeon`.
- Uses the standard AGPGART backend lifecycle but replaces generic GATT table handling with Efficeon-specific directory programming.

## Risks
- The file’s header comments already note unload and suspend-testing concerns, which are credible maintenance warnings.
- Correctness depends on explicit cache-line flushes after updating GATT tables; missing or wrong flush behavior would break translations.
- The use of static initialization guards and global table state suggests assumptions about only one active Efficeon bridge.

## Test/build signals
- Built with `CONFIG_AGP_EFFICEON`.
- Runtime signals include detection logs for the TM8000 series and debug traces from configure/TLB/GATT paths when enabled.
- Practical validation is successful bridge registration and repeated graphics workloads without translation failures on Efficeon hardware.
