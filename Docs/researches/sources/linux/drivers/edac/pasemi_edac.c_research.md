# Research: sources/linux/drivers/edac/pasemi_edac.c

## Purpose
- Implements EDAC support for the PA Semi PWRficient on-chip memory controller.
- Detects single-bit, multi-bit, and rank-failure events through PCI config space and maps the controller's rank configuration into EDAC csrows.

## Important APIs/Data Structures
- Register and bit definitions for controller enable, ECC control, scrub state, error status, and rank configuration dominate the file.
- `pasemi_edac_get_error_info()`: reads and acknowledges current error status bits, including SBE counter overflow handling.
- `pasemi_edac_process_error_info()`: reads `MCDEBUG_ERRLOG1A`, extracts the failing chip-select, and emits CE or UE EDAC events.
- `pasemi_edac_init_csrows()`: walks rank config registers, sizes each csrow/dimm, and fills page ranges and EDAC capabilities.

## Control Flow
- PCI probe first checks whether the memory controller is enabled through `MCCFG_MCEN`.
- It then enables logging for SBE/MBE/rank-failure conditions, allocates a two-layer EDAC MC object (chip-select plus channel), and derives controller capabilities from ECC-control and scrub registers.
- `pasemi_edac_init_csrows()` sizes each enabled rank by decoding `MCDRAM_RANKCFG_TYPE_SIZE_*`, updates the global `last_page_in_mmc`, and populates dimm metadata such as grain, memory type, and EDAC mode.
- Probe clears pending status via `pasemi_edac_get_error_info()` and registers the memory controller with `edac_mc_add_mc()`.
- Polling uses `pasemi_edac_check()`, which gets the sticky status and, if present, calls `pasemi_edac_process_error_info()` to raise CE/UE events at the appropriate csrow.
- Remove unregisters the EDAC controller and frees the `mem_ctl_info`.

## Dependencies
- Uses PCI config-space access exclusively; there is no MMIO mapping.
- Integrates with the EDAC core through the older csrow-oriented memory-controller interface.
- `opstate_init()` in module init determines the global EDAC poll/NMI mode policy.

## Integration Points
- Binds as a `pci_driver` to `PCI_VENDOR_ID_PASEMI` device `0xa00a`.
- Uses `mci->csrows[cs]` addressing, so it fits older EDAC data structures rather than only the newer DIMM-layer API.
- Exposes scrub capability flags based on the hardware's regular scrubbing and correction enable bits.

## Risks
- Global variables `last_page_in_mmc` and `system_mmc_id` accumulate across devices and make ordering significant.
- Error reporting uses the first page of a csrow rather than reconstructing the exact failing address from hardware logs.
- The driver writes logging and ECC-correction enable bits during probe but does not restore prior firmware state on remove.

## Test/Build Signals
- Probe depends on live PCI config-space reads; if the controller is disabled, the driver cleanly declines to bind.
- Polling support is explicit through `mci->edac_check = pasemi_edac_check`; there is no interrupt or injection path.
- Bring-up is visible via successful csrow population and `edac_mc_add_mc()` registration.
