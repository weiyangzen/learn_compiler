# Research: sources/linux/drivers/xen/mem-reservation.c

## Purpose
This file provides small Xen memory-reservation helpers for increasing/decreasing a guest reservation and, on PV MMU builds, updating virtual-address mappings and P2M state around reservation changes.

## Important APIs and Data Structures
`xen_scrub_pages` is a core parameter controlling default page scrubbing behavior. Exported APIs include `xenmem_reservation_increase()`, `xenmem_reservation_decrease()`, and PV-MMU-only `__xenmem_reservation_va_mapping_update()` and `__xenmem_reservation_va_mapping_reset()`. `EXTENT_ORDER` adapts Linux pages to Xen page granularity.

## Control Flow
Reservation increase populates a Xen memory reservation from PFN-based extents with `XENMEM_populate_physmap`. Reservation decrease releases GFN-based extents with `XENMEM_decrease_reservation`. PV mapping update/reset loops over pages, updates P2M entries, and calls `HYPERVISOR_update_va_mapping()` with either a machine-frame PTE or an invalid PTE.

## Dependencies
The file depends on Xen memory hypercalls, Xen page granularity macros, Linux page-to-PFN helpers, and optional PV MMU functions such as `set_phys_to_machine()`.

## Integration Points
`grant-table.c` uses these helpers for DMA-capable grant page allocation/free, decreasing the reservation before exposing DMA memory and increasing it again during teardown.

## Risks
PV MMU helpers require Xen and Linux page sizes to match, enforced with `BUILD_BUG_ON`. Hypercall return values are expected to match requested counts in callers. The increase helper expects PFNs while decrease expects GFNs, so passing the wrong frame type corrupts semantics.

## Test and Build Signals
Build signals include `CONFIG_XEN_HAVE_PVMMU` coverage for mapping helpers. Runtime signals include reservation increase/decrease returning the requested count, no `BUG_ON()` from VA mapping updates, and grant DMA allocation/free paths successfully restoring reservation and mappings.
