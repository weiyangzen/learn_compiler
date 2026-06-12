# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_cee.c

## Purpose
`bfa_cee.c` implements the CEE/DCBX helper for the BNA driver. It allocates DMA-backed buffers, sends mailbox requests to firmware for CEE attributes and statistics, byte-swaps firmware responses, dispatches completions, and fails outstanding operations when the IOC is disabled or failed.

## Important APIs/data structures
- Public APIs are `bfa_nw_cee_meminfo`, `bfa_nw_cee_mem_claim`, `bfa_nw_cee_attach`, and `bfa_nw_cee_get_attr`.
- Internal completion handlers include `bfa_cee_get_attr_isr`, `bfa_cee_get_stats_isr`, and `bfa_cee_reset_stats_isr`.
- `struct bfa_cee` stores pending flags, completion statuses, callback functions, DMA buffers, IOC pointer, IOC notification node, and mailbox command buffers.
- `bfa_cee_format_lldp_cfg`, `bfa_cee_format_cee_cfg`, and `bfa_cee_stats_swap` normalize big-endian firmware data into CPU order.

## Control flow
Attach registers a CEE mailbox ISR for `BFI_MC_CEE` and an IOC event notifier. Memory claim splits the caller-provided DMA area into attribute and stats buffers. `bfa_nw_cee_get_attr` checks IOC operational state and duplicate pending work, fills a CEE get-config request with the DMA address, queues it through the IOC mailbox layer, and returns immediately. Firmware responses enter `bfa_cee_isr`, which routes by message ID to the matching completion handler. IOC disabled/failed events clear pending operations and invoke callbacks with failure.

## Dependencies
This file depends on `bfa_cee.h`, `bfi_cna.h`, `bfa_ioc.h`, mailbox message definitions, DMA address helpers, endian conversion helpers, and IOC notification/queue APIs.

## Integration points
The BNA netdev layer uses this module to surface CEE/DCBX/LLDP state. It integrates with the shared IOC mailbox engine for firmware transport and with IOC notifications so CEE callers are not left waiting after firmware failure.

## Risks
The module assumes callers provide valid storage for returned attributes and callbacks; `BUG_ON` catches missing CEE/IOC pointers. Pending flags serialize one request of each type, so caller-side concurrency must respect `BFA_STATUS_DEVBUSY`. Endian conversion covers selected fields; adding fields to firmware structures requires matching conversion updates. IOC failure paths invoke callbacks from notification context, so callbacks must tolerate failure status and current locking context.

## Test/build signals
Build signals include successful linkage with `bfa_ioc.o` and `bfi_cna.h` message IDs. Runtime signals include successful CEE attribute retrieval, correct LLDP TTL/capability byte order, stats byte swapping when stats paths are used, duplicate request rejection with `BFA_STATUS_DEVBUSY`, and callback failure on IOC disable/failure.
