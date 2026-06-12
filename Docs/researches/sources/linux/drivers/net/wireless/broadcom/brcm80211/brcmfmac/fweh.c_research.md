# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fweh.c

## Purpose
Implements firmware event handling: event-name lookup, queueing, worker dispatch, IF event special handling, event mask activation, and handler registration.

## Important APIs/data structures
Public APIs are `brcmf_fweh_event_name`, `brcmf_fweh_attach`, `brcmf_fweh_detach`, `brcmf_fweh_register`, `brcmf_fweh_unregister`, `brcmf_fweh_activate_events`, `brcmf_fweh_process_event`, and `brcmf_fweh_p2pdev_setup`. Internal `struct brcmf_fweh_queue_item` stores copied event metadata and payload until worker processing.

## Control flow
Attach asks vendor code to allocate `brcmf_fweh_info`, allocates an event mask, initializes queue lock/list and work item. Incoming event packets are validated by `fweh.h` inline code, then `brcmf_fweh_process_event` filters by event range/registered handler/length, copies event data, and schedules the worker. The worker maps firmware codes to abstract codes, converts big-endian event fields, handles IF add/change/delete specially, and invokes registered handlers. Event activation builds an event mask from registered handlers, always includes IF, and delegates vendor activation before falling back to `event_msgs`.

## Dependencies
Uses Linux workqueues, spinlocks, lists, SKBs through headers, `cfg80211.h`, `core.h`, `fwil.h`, `proto.h`, `bus.h`, and `fwvid.h`.

## Integration points
Core registers watchdog handling; cfg80211/P2P/vendor modules register wireless event handlers. IF events create/remove `brcmf_if` objects and protocol interfaces.

## Risks
Handler table indexes are firmware event numbers after mapping; incorrect mapping breaks dispatch. IF event ordering affects netdev lifetime. Event payload length validation protects against overreads but handlers must validate their own payload structures.

## Test/build signals
Runtime event logs for association, scan, P2P, IF add/delete, and vendor auth events show health. Firmware event mask errors appear during preinit/activation.
