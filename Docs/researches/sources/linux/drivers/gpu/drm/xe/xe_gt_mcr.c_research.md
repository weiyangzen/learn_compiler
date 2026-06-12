# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_mcr.c

## Purpose
`xe_gt_mcr.c` implements multicast/replicated register steering for GT registers. It selects non-terminated steering targets per platform, serializes MCR access, programs steering selectors, supports unicast and multicast reads/writes, and dumps steering tables.

## Important APIs and Data Structures
Public APIs include `xe_gt_mcr_init_early`, `xe_gt_mcr_init`, `xe_gt_mcr_set_implicit_defaults`, `xe_gt_mcr_get_nonterminated_steering`, `xe_gt_mcr_unicast_read_any`, `xe_gt_mcr_unicast_read`, `xe_gt_mcr_unicast_write`, `xe_gt_mcr_multicast_write`, `xe_gt_mcr_get_dss_steering`, `xe_gt_mcr_steering_info_to_dss_id`, and `xe_gt_mcr_steering_dump`. The file contains many platform-specific `struct xe_mmio_range` tables and fills `gt->steering[]`, `gt->steering_dss_per_grp`, and `gt->mcr_lock`.

## Control Flow
Early init initializes the lock and selects steering range tables based on media/main GT type, graphics/media version, and platform. Normal init marks steering types initialized and calls target-selection functions for L3 bank, node, mslice, LNCF, DSS/XeCore, OADDRM/GPMXMT, SQIDI/PSMI, and GAM special cases. Access helpers determine whether a register needs explicit steering, acquire the software lock and newer hardware semaphore where required, program `MCR_SELECTOR` or `MTL_MCR_SELECTOR`, perform the read/write, restore multicast mode after unicast writes, and release the semaphore/lock.

## Dependencies
The file depends on GT register definitions, assertions, GT logging, topology masks, GuC hwconfig lookup for physical slice/subslice layout, MMIO helpers, and SR-IOV checks.

## Integration Points
GT early/full init calls MCR initialization and implicit-default programming. GT workarounds, CCS mode, host L2/compression setup, LRC workaround emission, debugfs steering dump, and other register programming use MCR read/write helpers. VF code is excluded because MCR registers are not available to VFs.

## Risks
Incorrect steering tables or targets can read zero from terminated units or silently drop writes. Newer platforms require coordination with firmware through `STEER_SEMAPHORE`; timeout only warns, so subsequent access may still proceed under contention. Callers must hold forcewake for the relevant domains. Unknown registers warn and steer to 0/0 as a guess. Platform detection must be updated when new replicated ranges are introduced.

## Test and Build Signals
Runtime validation includes steering debugfs dumps, register save/restore readback checks, platform bring-up without "Did not find MCR register" warnings, and correct behavior across fused topologies. KUnit or targeted tests should cover DSS group/instance conversions and hwconfig fallback paths.
