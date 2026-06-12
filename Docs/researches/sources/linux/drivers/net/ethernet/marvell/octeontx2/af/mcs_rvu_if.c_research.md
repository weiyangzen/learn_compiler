# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/mcs_rvu_if.c

## Purpose

`mcs_rvu_if.c` is the bridge between RVU mailbox clients and the MCS MACsec hardware driver. It implements mailbox handlers for MCS configuration, statistics, resource allocation, policy/table writes, control-packet rules, port operations, FLR cleanup, initialization, shutdown, and asynchronous interrupt notification to PF/VF functions.

## Important APIs and Data Structures

- `MBOX_UP_MCS_MESSAGES` is expanded through a local `M()` macro to create upward mailbox allocation helpers such as the MCS interrupt notification allocator.
- `rvu_mcs_init()` discovers MCS blocks, configures CN10K-B channels/LMAC bitmap, installs default bypass entries, sets ports operational, attaches RVU back-pointers, allocates PF/VF interrupt state, and creates the interrupt workqueue.
- `rvu_mcs_exit()` destroys the MCS interrupt workqueue.
- `mcs_add_intr_wq_entry()`, `mcs_notify_pfvf()`, and `mcs_intr_handler_task()` implement interrupt event filtering, queueing, and PF/VF mailbox notification.
- Mailbox handlers cover hardware info, interrupt config, stats, resource alloc/free, flow ID enable/write, PN table/threshold, SecY/SC/SA programming, port config, LMAC mode, PTP config, and control-packet rules.

## Control Flow

- Initialization begins with `mcs_get_blkcnt()`. If no MCS device exists, init is a no-op. For CN10K-B, channels and active LMAC bitmap are initialized from RVU/CGX data. Every discovered MCS block gets a bypass entry and port mode writes before mailbox services are fully usable.
- A PF/VF enables notifications through `rvu_mbox_handler_mcs_intr_cfg()`, which stores the requested interrupt mask in `mcs->pf` or `mcs->vf`.
- Hardware interrupt handlers in `mcs.c` and `mcs_cnf10kb.c` call `mcs_add_intr_wq_entry()`. That function applies the PF/VF mask, appends to `rvu->mcs_intrq_head`, and queues `rvu->mcs_intr_work`.
- The work handler removes queue entries under spinlock, sends an upward mailbox notification with MCS ID, interrupt mask, SA ID, LMAC ID, and PCIFUNC, then frees the queue entry.
- Resource mailbox paths serialize on `rvu->rsrc_lock`; stats paths serialize on `mcs->stats_lock` and force CNF10K-B clocks before reads.

## Dependencies

- Includes Linux type/device/module/PCI headers.
- Includes `mcs.h` for the MCS API, resource structures, interrupt event structures, and ops callbacks.
- Includes `rvu.h` for mailbox, PCIFUNC, workqueue, locking, hardware info, and resource infrastructure.
- Includes `mcs_reg.h` for direct PTP/custom-header register writes.
- Includes `lmac_common.h` for `is_lmac_valid()` used when building the CN10K-B active LMAC bitmap.

## Integration Points

- `mcs.c` supplies the lower-level register/resource/stat APIs called by mailbox handlers.
- `mcs_cnf10kb.c` and `mcs.c` enqueue interrupt events through `mcs_add_intr_wq_entry()`.
- RVU AF mailbox infrastructure calls the `rvu_mbox_handler_mcs_*` functions by message ID.
- CGX/RPM/LMAC topology feeds active-port setup through `rvu_mcs_set_lmac_bmap()` and PTP offset configuration through `rvu_mcs_ptp_cfg()`.
- FLR cleanup calls `rvu_mcs_flr_handler()` to free RX and TX resources owned by the reset PCIFUNC.

## Risks

- Many handlers validate `mcs_id` but do not validate resource IDs, directions, counts, or array bounds before passing requests to low-level register functions.
- `rvu_mbox_handler_mcs_alloc_resources()` returns 0 even when allocation fails; failure is only logged and partially reflected in response counts.
- `rvu_mbox_handler_mcs_alloc_ctrl_pkt_rule()` leaves `offset` uninitialized if `rule_type` is outside known cases.
- `rvu_mcs_set_lmac_bmap()` declares `unsigned long lmac_bmap` without initializing it before setting bits.
- Interrupt notification depends on `mcs->pf`/`mcs->vf` being allocated in `rvu_mcs_init()`; hardware interrupts before that point would be unsafe.
- Several direct write handlers allow a mailbox client to program tables without checking PCIFUNC ownership of the referenced resource ID.

## Test and Build Signals

- Build signals include successful MBOX macro expansion, handler prototype matching, and linkage to lower-level MCS APIs.
- Initialization tests should cover systems with zero MCS blocks, one CN10K-B block, and multiple CNF10K-B blocks.
- Mailbox tests should cover invalid `mcs_id`, invalid direction/resource type/rule type, allocation exhaustion, FLR cleanup, and ownership enforcement.
- Interrupt tests should verify mask filtering for PF and VF PCIFUNCs, queue ordering, workqueue teardown, and upward mailbox notification contents.
- Stats tests on CNF10K-B should verify `mcs_set_force_clk_en(true)` and `false` bracket reads.
