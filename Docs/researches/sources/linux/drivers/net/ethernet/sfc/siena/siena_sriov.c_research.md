# Research: sources/linux/drivers/net/ethernet/sfc/siena/siena_sriov.c

## Purpose
`siena_sriov.c` implements Siena PF-side SR-IOV and VFDI support. It enables firmware SR-IOV, allocates per-VF backend state, receives VF mailbox events, interprets VF requests, initializes and flushes VF queues, manages VF RX/TX filters, publishes peer/status information to guests, handles VF reset notifications, and implements PF netlink VF configuration callbacks.

## Important APIs/data structures
- `struct siena_vf` stores per-VF PCI identity, VFDI request sequencing, request/status DMA buffers, filter state, queue masks/counts, flush wait queue, status lock, peer pages, evq0 reset data, and reset/request work items.
- `struct efx_memcpy_req` models MC-assisted DMA copy records between PF memory, inline buffers, and VF address spaces.
- `efx_siena_sriov_probe/init/fini/reset/flr/event()` are the lifecycle and event entry points exported through `siena_sriov.h` and `siena_a0_nic_type`.
- VFDI operation handlers include `efx_vfdi_init_evq()`, `efx_vfdi_init_rxq()`, `efx_vfdi_init_txq()`, `efx_vfdi_fini_all_queues()`, filter operations, and status-page operations.
- `efx_init_sriov()` and `efx_fini_sriov()` create/destroy the private single-threaded `sfc_vfdi` workqueue.

## Control flow
Probe first asks firmware to disable/report SR-IOV, records `vi_scale` and available VF count, and installs an extra IOV channel type. Init enables firmware SR-IOV, allocates a DMA `vfdi_status`, allocates and initializes `struct siena_vf` entries, reserves buffer-table ranges, records VF PCI requester IDs, enables user events, then calls `pci_enable_sriov()`. VF mailbox events arrive in NAPI, are decoded as four 16-bit address words with sequence checks, and queue `efx_siena_sriov_vfdi()` once a page-aligned request address is assembled.

The VFDI worker MC-DMAs the request page from the VF, dispatches by `req->op`, clears `busy`, and replies by DMA-writing `rc` and `op=VFDI_OP_RESPONSE`. Queue init handlers validate VF-relative queue indexes and buffer counts, program buffer table entries and EVQ/RXQ/TXQ descriptor pointer tables, and track initialized queues in bitmasks. Queue finalization flushes TX queues by register writes and RX queues by MCDI, waits for flush events, retries failed RX flushes, clears descriptor tables and buffer entries, and resets masks.

Status/peer updates are serialized by `local_lock` and per-VF `status_lock`, written to VF DMA pages using generation counters, and announced with VFDI status events. Resets fill guest evq0 memory with reset events, reinitialize evq0, and poke its read pointer to interrupt the guest. Fini disables user events, cancels work, disables PCI SR-IOV, frees VF/local/status resources, and tells firmware to disable SR-IOV.

## Dependencies
This file depends on Siena MCDI, filters, channel extra types, Falcon-architecture register/table access, PCI SR-IOV config-space helpers, VFDI layout from `vfdi.h`, and constants from `siena_sriov.h`. It also uses netdev RTNL locking around flush flow-control changes and VF init-count publication.

## Integration points
`siena.c` wires these functions into `siena_a0_nic_type`. `siena_sriov.h` exposes event, flush, FLR, reset, and netlink VF operations. VF guests interact only through hardware user-event mailboxes and DMA pages defined in `vfdi.h`. The PF filter table is used to enforce/administer VF MAC/VLAN/spoof-check policy and RX delivery.

## Risks
The VFDI request path is concurrency-sensitive: mailbox events run in NAPI, request execution runs in a private workqueue, and `busy`, sequence numbers, locks, and memory barriers must prevent overlapping VF requests and stale status. Queue mask accounting appears delicate; regressions can wedge flush waits or leak initialized VF queues. MC-assisted DMA copy records must use correct requester IDs and page-aligned VF addresses. The source snapshot includes duplicated lines in several functions, which would be a build risk if present literally.

## Test/build signals
Runtime signals include `pci_enable_sriov()` success, probe logs reporting enabled VF/VI counts, VFDI request debug logs, ratelimited invalid request errors, FLR logs, and descriptor-fetch reset scheduling. Build coverage depends on `CONFIG_SFC_SIENA_SRIOV` and requires all register field names, MCDI commands, filter APIs, and `struct siena_nic_data` members to match.
