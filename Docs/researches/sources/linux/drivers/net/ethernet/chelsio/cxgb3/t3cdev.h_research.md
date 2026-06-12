# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/t3cdev.h

## Purpose

`t3cdev.h` defines the small device-facing interface used by cxgb3 offload clients. It names T3 chip classes, provides a fixed device-name size, forward-declares the client type, and defines `struct t3cdev`, the callback and state container that connects the low-level adapter driver with upper-layer offload consumers.

## Important APIs and data structures

- `T3CNAMSIZ` sets the maximum T3C device name storage to 16 bytes.
- `enum t3ctype` classifies hardware as `T3A`, `T3B`, or `T3C`.
- `struct t3cdev` contains:
  - `name`, `type`, `ofld_dev_list`, `lldev`, and `proc_dir` for identification, list membership, associated Linux netdev, and procfs exposure.
  - Callback pointers `send`, `recv`, `ctl`, and `neigh_update`.
  - Driver/private extension pointers `priv`, `l2opt`, `l3opt`, `l4opt`, `ulp`, and `ulp_iscsi`.
- `struct cxgb3_client` is forward-declared for client registration/use elsewhere.

## Control flow

This header has no executable control flow. Runtime behavior is callback-driven: the low-level driver fills a `struct t3cdev`, then offload clients call `send`/`ctl` or receive batched packets through `recv`. Neighbor changes can be propagated through `neigh_update`.

## Dependencies

The header includes Linux list, atomic, netdevice, procfs, SKB, and neighbour definitions. It also relies on RCU annotation support for `void __rcu *l2opt`. The callback signatures couple the interface to `struct sk_buff`, `struct net_device`, and `struct neighbour`.

## Integration points

- `sge.c` uses `struct t3cdev` for offload Tx and Rx: `t3_offload_tx()` accepts a `struct t3cdev *`, and receive processing calls `adapter->tdev.recv()`.
- The `send` callback is expected to transmit offload SKBs through the low-level driver; the `recv` callback accepts an array of SKBs and a packet count.
- `ctl` provides a generic request/data control channel for offload clients.
- `neigh_update` allows neighbor-cache changes to be reflected into offload state.

## Risks

- Callback pointers are unchecked in the struct definition. Callers must ensure initialization and lifetime are valid before invoking them.
- `recv` uses batched `struct sk_buff **` ownership conventions that must be consistent between producer and client, or packets can be leaked or freed incorrectly.
- The optional protocol pointers are untyped `void *` fields, so type safety is enforced only by surrounding code.
- `l2opt` is RCU-protected, which requires readers and writers to follow the correct RCU discipline outside this header.

## Test and build signals

- Build signals include successful compilation of offload code using `struct t3cdev` callback signatures.
- Runtime signals include successful offload packet transmission through `send`, receive batching through `recv`, control requests through `ctl`, and safe teardown without callbacks racing freed state.
- Concurrency review should focus on list membership, callback lifetime, and RCU use of `l2opt`.
