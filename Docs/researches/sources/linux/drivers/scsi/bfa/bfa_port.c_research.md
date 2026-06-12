# Research: sources/linux/drivers/scsi/bfa/bfa_port.c

## Purpose
`bfa_port.c` implements the physical port module and the CEE module mailbox operations. The physical port half handles enable, disable, get-stats, clear-stats, DMA memory claiming, IOC event cleanup, mailbox response dispatch, and D-port/PBC guards. The CEE half handles get-attributes, get-stats, reset-stats, DMA memory claiming, mailbox response dispatch, and IOC failure cleanup.

## Important APIs/Data Structures
- `bfa_port_meminfo()` returns the DMA memory needed for `union bfa_port_stats_u`, rounded to `BFA_DMA_ALIGN_SZ`.
- `bfa_port_mem_claim()` binds port stats DMA virtual and physical addresses.
- `bfa_port_attach()` initializes port state, registers the `BFI_MC_PORT` mailbox ISR, and registers an IOC notification callback.
- `bfa_port_enable()` and `bfa_port_disable()` send `BFI_PORT_H2I_ENABLE_REQ` or `BFI_PORT_H2I_DISABLE_REQ` after checking PBC, IOC disabled/failure, D-port, and pending-operation conditions.
- `bfa_port_get_stats()` sends `BFI_PORT_H2I_GET_STATS_REQ` with a firmware-visible DMA address.
- `bfa_port_clear_stats()` sends `BFI_PORT_H2I_CLEAR_STATS_REQ`.
- `bfa_port_isr()` dispatches firmware responses to enable, disable, get-stats, or clear-stats completion handlers.
- `bfa_port_notify()` fails pending port operations and clears D-port state on IOC disabled or failed events.
- `bfa_cee_meminfo()`, `bfa_cee_mem_claim()`, `bfa_cee_attach()`, `bfa_cee_get_attr()`, `bfa_cee_get_stats()`, and `bfa_cee_reset_stats()` provide the same mailbox/DMA/callback pattern for CEE.

## Control Flow
Port attach records device, IOC, and trace pointers; clears pending flags; registers the port mailbox ISR with `bfa_ioc_mbox_regisr()`; initializes `ioc_notify`; links it into `ioc->notify_q`; and timestamps stats reset time. Enable and disable requests validate state, populate `port->endis_mb`, set callback and pending fields, set the mailbox header with `bfi_h2i_set()`, and queue the command through `bfa_ioc_mbox_queue()`. Firmware responses arrive through `bfa_port_isr()`, which ignores stale responses if the matching pending flag is already false, then clears pending and calls the saved callback.

Stats retrieval stores the caller's stats pointer and callback, marks `stats_busy`, writes the stats DMA address into the mailbox request, and queues it. On successful response, `bfa_port_get_stats_isr()` copies from DMA memory, swaps firmware endian/pair ordering through `bfa_port_stats_swap()`, and computes `secs_reset` from current time minus `stats_reset_time`. Clear-stats completion updates the reset timestamp.

CEE attach registers a separate `BFI_MC_CEE` mailbox ISR and IOC notification callback. CEE get-attr/get-stats paths verify IOC operational state and pending flags, set DMA addresses, save callbacks, and queue mailbox commands. CEE response handlers copy DMA data on success, convert select LLDP fields or stats words, clear pending flags, and call callbacks. IOC disabled/failed events complete any pending CEE operations with `BFA_STATUS_FAILED`.

## Dependencies
The file includes `bfad_drv.h`, `bfa_defs_svc.h`, `bfa_port.h`, `bfi.h`, and `bfa_ioc.h`. It depends on IOC predicates, mailbox queue/registration, DMA endian address helpers, BFI port and CEE message structures, BFA status codes, trace macros, queue/list helpers, `ktime_get_seconds()`, endian conversion helpers, and `WARN_ON()`.

## Integration Points
- Uses `struct bfa_port_s` and `struct bfa_cee_s` declared in `bfa_port.h`.
- Registers with the IOC mailbox layer for `BFI_MC_PORT` and `BFI_MC_CEE`.
- Registers IOC notifications so pending module requests are completed when IOC disables or fails.
- Uses `bfa_ioc_portid()` to address firmware messages to the correct adapter port.
- Relies on `bfa_ioc_mbox_queue()` to serialize asynchronous firmware commands and on firmware DMA writes for stats/attribute payloads.

## Risks
- The port module has one pending enable/disable slot and one pending stats slot. Concurrent callers receive `BFA_STATUS_DEVBUSY`, so higher layers must serialize or retry.
- Callback pointers are invoked from response/notification paths and then cleared in some but not all handlers; callback lifetime and reentrancy need care.
- `bfa_port_stats_swap()` treats the stats union as paired 32-bit words and swaps differently by host endian. Any firmware stats layout change can break conversion.
- `bfa_cee_get_stats_isr()` writes `cpu_to_be32()` over copied stats words, which is an unusual direction for host-consumed stats and should be checked against expected data representation.
- Stale firmware responses are ignored if pending flags are false, so timeout paths must clear flags deliberately and tolerate late completions.
- IOC failure notification completes pending operations with failed status but does not cancel already queued firmware mailbox commands in this file.

## Test/Build Signals
Build signals include matching BFI message structure definitions, CEE/port mailbox IDs, and `bfa_port.h` prototypes. Runtime signals should cover port attach, enable/disable success and busy/error guards, pending operations completed on IOC failure, stats DMA copy and endian conversion, clear-stats timestamp reset, CEE get-attr/get-stats/reset-stats callbacks, and ignored late mailbox responses after pending flags clear.
