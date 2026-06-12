# Research: sources/linux/drivers/nfc/nfcsim.c

## Purpose
Implements an in-kernel NFC digital simulator that creates two paired virtual NFC devices. It lets initiator and target digital operations exchange skb frames through linked in-memory queues, with debugfs support for deliberately dropping frames.

## Important APIs/data structures
`struct nfcsim` represents a simulated NFC digital device, work items, inbound/outbound links, RF state, command callback, timeout, and `dropframe` control. `struct nfcsim_link` contains a mutex, waitqueue, current skb, RF/mode metadata, condition flag, and shutdown state. `nfcsim_digital_ops` provides initiator configure/send, target listen/configure/send, abort, and RF switch callbacks.

## Control flow
Module init allocates two links, initializes debugfs, creates two devices with crossed `link_in`/`link_out`, and registers both with the NFC digital core. Sending stores an skb in the peer link, schedules receive work immediately, and schedules delayed send wakeup after a random 3-10 ms delay unless `dropframe` discards it. Receive work waits for a matching frame, validates RF technology and opposite mode, then invokes the digital completion callback. Abort cancels receive by waking the waitqueue with mode `NONE`; shutdown wakes blocked receivers and frees devices.

## Dependencies
Depends on the NFC digital stack, debugfs, workqueues, waitqueues, skbs, random bytes, mutexes, and module init/exit infrastructure.

## Integration points
Registers as `nfc_digital_dev` devices and reports only `NFC_PROTO_NFC_DEP_MASK` with digital CRC capabilities. Debugfs exposes `nfcsim/nfcX/dropframe` for fault injection.

## Risks
The simulator stores only one skb per link, so overlapping sends overwrite previous pending frames. `link->cond` is reset outside the link mutex after receive, which is simple but worth preserving carefully. Init error cleanup can free links before both device globals are assigned; exit assumes successful full initialization.

## Test/build signals
Build requires NFC digital support and debugfs for optional fault injection. Runtime signals include two registered virtual NFC devices, successful NFC-DEP exchanges between them, timeout behavior from receive waits, and observable dropped frames when debugfs `dropframe` is set.
