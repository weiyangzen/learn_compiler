# Research: sources/linux/net/hsr/hsr_netlink.h

## Purpose

`hsr_netlink.h` declares the HSR/PRP netlink interface used inside the HSR module. It exposes initialization and teardown hooks for the module lifecycle and event helpers used by node/ring monitoring code.

## Important APIs and Data Structures

- `hsr_netlink_init()` registers the rtnetlink link type and HSR generic netlink family.
- `hsr_netlink_exit()` unregisters those control-plane interfaces.
- `hsr_nl_ringerror()` emits a generic netlink event when traffic from a node is only observed on one slave port.
- `hsr_nl_nodedown()` emits a generic netlink event before an inactive node is removed.
- Forward declarations of `struct hsr_priv` and `struct hsr_port` avoid pulling in full private definitions for users of this header.

## Control Flow

The header has no executable control flow beyond declarations. HSR module initialization calls `hsr_netlink_init()`, later code calls the event helpers as topology or node-aging events occur, and module removal calls `hsr_netlink_exit()`.

## Dependencies

It includes Ethernet address sizing, module declarations, and UAPI HSR netlink definitions from `uapi/linux/hsr_netlink.h`. The declared functions depend on `hsr_priv` and `hsr_port` definitions provided by `hsr_main.h` at implementation sites.

## Integration Points

`hsr_netlink.c` provides all implementations. Monitoring and frame-registry code can include this header to notify userspace about ring errors and node removals without depending on the netlink implementation details.

## Risks

The event helpers take raw `unsigned char addr[ETH_ALEN]` buffers, so callers must ensure the address remains valid for the duration of the call. The lifecycle functions are `__init`/`__exit`, so they must only be used in module initialization/removal paths. Header users still need correct locking context for the `hsr_priv` and `hsr_port` objects passed to event helpers.

## Test and Build Signals

Build signals include successful inclusion from both netlink implementation and non-netlink HSR code without circular dependencies. Runtime signals include netlink family/link registration during module load, clean unregister during unload, and observable ring-error/node-down multicast events when frame-registry code invokes the helpers.
