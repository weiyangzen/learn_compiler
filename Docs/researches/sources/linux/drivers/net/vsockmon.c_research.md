# Research: sources/linux/drivers/net/vsockmon.c

## Purpose
`vsockmon.c` implements a lightweight rtnetlink-created monitor netdevice for AF_VSOCK traffic. It registers a `vsockmon` link kind, attaches a `vsock_tap` on open, reports captured traffic through normal netdevice receive statistics, and behaves similarly to monitor devices such as `nlmon`.

## Important APIs/Data Structures
- `struct vsockmon` contains the `struct vsock_tap` registered with the vsock core.
- `vsockmon_open()` initializes tap ownership (`dev` and `THIS_MODULE`) and calls `vsock_add_tap()`.
- `vsockmon_close()` removes the tap through `vsock_remove_tap()`.
- `vsockmon_xmit()` accounts and drops transmitted SKBs; the device is for observation rather than forwarding.
- `vsockmon_get_stats64()` reads per-CPU lightweight stats.
- `vsockmon_change_mtu()` enforces a minimum MTU large enough for `struct af_vsockmon_hdr`.
- `vsockmon_setup()` configures ARPHRD type, no-queue behavior, netdev/ethtool ops, features, MTU, and per-CPU stat type.
- `vsockmon_link_ops` registers rtnetlink kind `"vsockmon"`.

## Control Flow
Module initialization registers the rtnetlink link ops. When user space creates and opens a `vsockmon` device, `vsockmon_open()` registers the tap with the vsock core. Captured packets are delivered by the vsock tap infrastructure to the monitor device; transmitted packets sent to this netdevice are simply counted and freed. Closing the device removes the tap, and module exit unregisters the link kind.

## Dependencies
- Linux netdevice, ethtool, rtnetlink, per-CPU lightweight stats, SKB, and module APIs.
- AF_VSOCK tap APIs from `net/af_vsock.h`.
- Public vsock monitor header `uapi/linux/vsockmon.h`.
- Virtio-vsock maximum packet size for the default MTU calculation.

## Integration Points
- User space creates the interface with rtnetlink kind `vsockmon`.
- The AF_VSOCK core uses the registered `vsock_tap` to mirror vsock packets to the monitor device.
- Packet capture and network tooling identify the device by `ARPHRD_VSOCKMON`.
- EtHTool link reporting always returns link up.

## Risks
- The monitor depends on open/close tap registration symmetry; missing removal would leave stale tap state.
- MTU must remain at least large enough for `af_vsockmon_hdr`; too-small MTUs would make captured frames invalid.
- Transmit is intentionally a sink; users expecting forwarding semantics will only see local stats increments and dropped SKBs.
- Module reference ownership is carried in the tap, so changes to tap setup must preserve lifetime safety.

## Test/Build Signals
- Build coverage requires vsock and vsock monitor support plus rtnetlink link-device infrastructure.
- Runtime checks should create a `vsockmon` link, bring it up/down, verify `vsock_add_tap()` and `vsock_remove_tap()` success, capture vsock traffic, read RX stats, and confirm invalid MTU values are rejected.
- `MODULE_ALIAS_RTNL_LINK("vsockmon")` supports autoloading when user space requests the link kind.
