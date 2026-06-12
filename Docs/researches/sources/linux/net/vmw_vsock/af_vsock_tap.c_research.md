# Research: sources/linux/net/vmw_vsock/af_vsock_tap.c

## Purpose
`af_vsock_tap.c` implements AF_VSOCK packet tap delivery for vsock monitoring devices. It allows vsock transports to clone a monitor-formatted `sk_buff` and transmit it to registered `ARPHRD_VSOCKMON` network devices.

## Important APIs/Data Structures
- `vsock_tap_all`: RCU-protected global list of registered taps.
- `vsock_tap_lock`: spinlock protecting tap list updates.
- `vsock_add_tap()` and `vsock_remove_tap()`: exported registration API for vsock monitor devices.
- `vsock_deliver_tap()`: exported packet-delivery API that accepts a builder callback and opaque packet pointer.
- `__vsock_deliver_tap_skb()`: clones a monitor skb and transmits it through `dev_queue_xmit()`.

## Control Flow
A monitor device registers a `struct vsock_tap` through `vsock_add_tap()`, which validates the device type, takes a module reference, and adds the tap to the RCU list. Removal searches for the exact tap pointer, deletes it with RCU semantics, synchronizes network readers, and drops the module reference.

Transports call `vsock_deliver_tap()` with a callback that can build a monitoring skb only when taps exist. The function enters an RCU read-side section, skips work if the list is empty, builds one skb, clones it once per tap, queues clones to each device, and consumes the original monitor skb afterward.

## Dependencies
This file depends on `net/af_vsock.h` for `struct vsock_tap`, Linux network device APIs, RCU list traversal, module reference management, and `ARPHRD_VSOCKMON` from `linux/if_arp.h`.

## Integration Points
`virtio_transport_common.c` uses this layer through `vsock_deliver_tap()` after converting virtio-vsock packet headers to `vsockmon` headers. External monitor drivers integrate by registering taps and receiving cloned skb traffic through normal netdevice transmit paths.

## Risks
Tap list concurrency is subtle: writers use a spinlock and readers use RCU, so removal must keep `synchronize_net()`. Packet builders run under RCU and should use atomic allocation or otherwise avoid sleeping assumptions. A bad monitor device type is rejected, but a failing `dev_queue_xmit()` stops delivery to later taps.

## Test/Build Signals
Build signals are symbol resolution for `vsock_add_tap`, `vsock_remove_tap`, and `vsock_deliver_tap` inside the core `vsock` module. Runtime signals include successful registration/removal of a vsockmon device, monitor packets appearing during vsock traffic, clean module reference accounting, and no use-after-free under concurrent traffic and tap removal.
