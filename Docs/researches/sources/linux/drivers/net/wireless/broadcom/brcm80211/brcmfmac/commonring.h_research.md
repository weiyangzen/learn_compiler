# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/commonring.h

## Purpose
Declares the transport-neutral common ring structure and operations used by brcmfmac ring-based protocols.

## Important APIs/data structures
`struct brcmf_commonring` stores read, write, and flush pointers; ring depth; item length; backing buffer address; callback pointers for ringing and pointer updates; callback context; spinlock state; initialization/full flags; and `outstanding_tx`. APIs cover callback registration, configuration, locking, write availability, single/multiple reservation, write completion/cancelation, read pointer acquisition, and read completion. Macros expose item count and item length.

## Control flow
Users configure the ring, lock it around critical paths as needed, reserve descriptors, fill them, complete writes, and consume device-produced descriptors through read pointer helpers. The header intentionally leaves hardware synchronization to callbacks.

## Dependencies
Relies on Linux spinlocks, atomics, integer types, and definitions supplied by included users. It is paired directly with `commonring.c`.

## Integration points
Msgbuf/PCIe layers embed or allocate `brcmf_commonring` for host-to-device and device-to-host queues. Bus code installs callbacks that synchronize with shared memory or device registers.

## Risks
The struct is mutable and exposed, so callers can bypass invariants. `flags` is stored in the ring for lock/unlock pairing, making nested locking on the same ring invalid.

## Test/build signals
Compile checks are driven by ring users. Runtime validation is packet throughput without deadlocks, descriptor leaks, or unbounded `outstanding_tx`.
