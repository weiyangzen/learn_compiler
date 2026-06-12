# Research: sources/linux/tools/testing/selftests/drivers/net/hw/nk_qlease.py

## Purpose
This test validates queue leasing between a physical NIC RX queue and a netkit namespace queue, especially for io-uring zero-copy receive (`iou-zcrx`). It verifies queue lease netlink attributes, traffic delivery through the leased queue, XDP exclusion while memory-provider state is active, and cleanup after netkit destruction.

## Important APIs and Data Structures
The script uses `NetDrvContEnv` to create the forwarded netkit topology, `NetdevFamily.queue_create()` and `queue_get()` for lease creation and inspection, and `EthtoolFamily.rings_get()` / `rings_set()` for ring and header-data-split configuration. `cfg.src_queue` selects the physical RX queue, while `cfg.nk_queue` stores the leased queue ID returned in the namespace.

## Control Flow
`main()` requires at least two combined channels, creates an RX queue lease from the netkit guest queue to the selected physical queue, deploys the local `iou-zcrx` binary remotely, and runs four cases. The cases steer traffic to the source queue using ethtool ntuple rules, run the io-uring zero-copy receiver in the namespace, inspect queue attributes, reject XDP attachment while io-uring is active, and finally delete the netkit host interface to confirm lease and io-uring state are removed.

## Dependencies
The test depends on IPv6, netkit, TC BPF forwarding, ethtool RX flow steering, netdev generic netlink queue APIs, the `iou-zcrx` helper binary, and driver support for TCP data split / memory provider queue state.

## Integration Points
It spans the physical NIC driver, netkit, netdev queue netlink, ethtool rings/RSS/ntuple operations, XDP attachment, and io-uring zero-copy receive. It also relies on `NetNSEnter` to issue queue creation from the guest namespace.

## Risks
The test mutates queue counts, ring sizes, TCP data split, RSS indirection, ntuple rules, TC filters, and netkit devices. Cleanup is carefully deferred, but `test_destroy()` intentionally destroys core topology and must remain last. Timing-sensitive queue state removal uses short sleeps and a thread to terminate the receiver while `ip link del` waits for references.

## Test and Build Signals
Success requires queue lease attributes to report the correct ifindex, queue ID, type, and namespace ID; io-uring state to appear while the receiver runs; XDP attachment to fail during active memory-provider use; and state to disappear after teardown. Skips cover missing IPv6, insufficient queues, or unsupported helper features.
