# Research: sources/linux/net/xfrm/xfrm_device.c

## Purpose
`xfrm_device.c` implements XFRM hardware offload integration for states, policies, transmit validation/resume, and netdevice lifecycle cleanup. It supports crypto offload and packet offload when `CONFIG_XFRM_OFFLOAD` is enabled, and validates devices even when offload is disabled.

## Important APIs/data structures
- `validate_xmit_xfrm()` prepares skb pointers and calls device transform offload before hard transmit.
- `xfrm_dev_state_add()` attaches an XFRM state to a device's `xfrmdev_ops`.
- `xfrm_dev_policy_add()` attaches packet-offload policies to devices.
- `xfrm_dev_offload_ok()` checks MTU, mode, extensions/options, and driver-specific readiness.
- `xfrm_dev_resume()` and `xfrm_dev_backlog()` retry deferred transmit.
- `xfrm_dev_init()` registers the netdevice notifier.

## Control flow
State or policy add validates flags, direction, device presence, driver callbacks, ESN support, and transform type support before calling driver add hooks. On transmit, `validate_xmit_xfrm()` handles wrong-device packet offload drops, backlog deferral, GSO segmentation for rerouted or sequence-overflowed packets, outer mode pointer preparation, and driver `xmit()` calls. Netdevice notifications reject invalid feature/callback combinations and flush offloaded states/policies on down or unregister.

## Dependencies
The file depends on netdevice feature bits, `xfrmdev_ops`, XFRM state/policy structures, skb sec paths, GSO helpers, softnet backlog queues, route lookup, and tunnel-size helpers from `xfrm_output.c`.

## Integration points
It is called from XFRM user state/policy creation, output path offload decisions, and net core transmit validation. Drivers integrate by advertising `NETIF_F_HW_ESP` and implementing `xfrmdev_ops` callbacks.

## Risks
Offload direction, packet-vs-crypto mode, and device mismatch checks are security-sensitive because a packet must not bypass XFRM processing. GSO sequence overflow, tunnel size checks, IPv4 options, IPv6 extension headers, and ESN support can force fallback or drop. Netdevice unregister must flush all references to avoid stale device pointers.

## Test/build signals
Build with and without `CONFIG_XFRM_OFFLOAD`. Runtime signals include successful state/policy offload to capable devices, expected rejection for unsupported packet offload, fallback for non-packet crypto offload when allowed, drops on wrong packet-offload device, backlog retry behavior, and flushes on `NETDEV_DOWN`/`NETDEV_UNREGISTER`.
