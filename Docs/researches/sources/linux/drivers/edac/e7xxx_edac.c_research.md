# Research: sources/linux/drivers/edac/e7xxx_edac.c

## Purpose
This file implements EDAC support for Intel E7205/E7500/E7501/E7505 memory controllers. It discovers topology through PCI config space, decodes correctable and uncorrectable DRAM events, and registers both the memory-controller EDAC object and a generic PCI EDAC control.

## Important APIs/data structures
- `struct e7xxx_pvt`: private state holding the bridge/error-check PCI function and memory remap limits.
- `struct e7xxx_error_info`: compact snapshot of DRAM first/next error bits plus CE/UE address and syndrome capture.
- `e7xxx_get_error_info()`: reads DRAM first/next error registers, pulls CE/UE address/syndrome data when indicated, and clears sticky hardware bits.
- `e7xxx_process_error_info()`: decides whether to emit detailed reports or overflow/no-info reports for first vs. next errors.
- `process_ce()` and `process_ue()`: translate hardware logs into EDAC reports, including row lookup and channel inference for CEs.
- `e7xxx_init_csrows()`: builds csrow/channel/DIMM metadata from DRC, DRB, and DRA register contents, including EDAC mode selection.
- `ctl_page_to_phys()`: remaps logged controller pages through TOLM/remap windows for scrub and addressing correctness.

## Control flow
- Module init runs `opstate_init()` and registers the PCI driver.
- `e7xxx_init_one()` enables the PCI device and forwards to `e7xxx_probe1()`.
- Probe allocates an `mci`, selects layer sizes based on channel mode, fills capability metadata, initializes csrows/DIMMs from PCI config registers, stores remap windows, clears stale error state, and registers the MC with EDAC.
- Probe also creates a generic PCI EDAC control object for non-memory PCI-side reporting.
- `e7xxx_check()` snapshots error registers and feeds them to `e7xxx_process_error_info()`.
- The decode path emits detailed reports for first CE/UE entries and reduced-information overflow reports when “next” error registers indicate additional events after the first.
- Remove tears down the PCI EDAC control, removes the MC from EDAC, releases PCI references, and frees memory.

## Dependencies
- PCI APIs and Intel device IDs.
- EDAC MC core and generic EDAC PCI support.
- Legacy csrow/channel compatibility interfaces used by older EDAC drivers.

## Integration points
- The driver sets `mci->ctl_page_to_phys`, allowing generic EDAC CE handling to invoke software scrubbing on remapped controller pages.
- EDAC mode advertised per DIMM depends on channel mode and device width, so generic sysfs consumers see controller-specific SECDED vs. S4ECD4ED capability.
- The code uses the shared global `edac_op_state` module parameter to choose polling vs. NMI ownership.

## Risks
- Logged CE/UE addresses are converted with fixed shifts and comments note they should really use `PAGE_SHIFT`; portability assumptions are narrow.
- Channel inference from syndrome is heuristic and chipset-specific.
- As with other older PCI EDAC drivers, topology and remap handling encode legacy hardware assumptions that are easy to regress.
- “Next error” overflow paths necessarily lose per-event location detail.

## Test/build signals
- Built as a PCI driver module with multiple Intel device IDs.
- Successful runtime setup includes both MC registration and optional generic PCI EDAC control creation.
- Exposed module parameter `edac_op_state` is a signal that this driver participates in the older poll-vs-NMI EDAC ownership model.
