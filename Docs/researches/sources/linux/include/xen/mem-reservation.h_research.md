# Research: sources/linux/include/xen/mem-reservation.h

## Purpose
`mem-reservation.h` declares Linux helper APIs for changing Xen memory reservations and maintaining PV virtual-address mappings around page population or release.

## Important APIs/data structures
- `xen_scrub_pages` controls whether released/newly handled pages are cleared.
- `xenmem_reservation_scrub_page()` clears a highmem-capable page when scrubbing is enabled.
- `xenmem_reservation_va_mapping_update()` and `xenmem_reservation_va_mapping_reset()` wrap PV MMU mapping updates when `CONFIG_XEN_HAVE_PVMMU` and `xen_pv_domain()` are true.
- `xenmem_reservation_increase()` and `xenmem_reservation_decrease()` are the exported reservation change declarations.

## Control flow
Callers prepare page/frame arrays, optionally update PV VA mappings after Xen returns new frames, scrub pages if configured, and call increase/decrease helpers to modify the domain reservation. On non-PV or non-PVMMU builds, mapping update/reset inline functions compile to no-ops.

## Dependencies
The header includes `linux/highmem.h` for `clear_highpage()` and `xen/page.h` for Xen PFN helpers and `xen_pv_domain()`.

## Integration points
It is used by Xen ballooning, unpopulated-page allocation, memory hotplug, and code paths that need to reconcile Linux `struct page` mappings with Xen frame ownership.

## Risks
Skipping mapping reset/update in PV contexts can leave stale machine mappings. Scrubbing is security-sensitive but can add cost. Frame arrays must match page arrays by index.

## Test/build signals
Build signals are configuration-dependent declarations resolving under PVMMU and non-PVMMU builds. Runtime signals include successful balloon increase/decrease operations and absence of stale data exposure when `xen_scrub_pages` is enabled.
