# Research: sources/linux/drivers/usb/gadget/function/u_ether.c

## Purpose
This file implements the shared Ethernet-over-USB link-layer engine for gadget functions such as ECM, EEM, NCM, RNDIS, and subset. It owns the Linux `net_device`, USB request pools, RX/TX queueing, MAC address setup, carrier transitions, suspend/resume behavior, and exported helpers used by individual function drivers.

## Important APIs and Data Structures
`struct eth_dev` stores the netdev, gadget pointer, current `struct gether` USB link, TX/RX request freelists, RX frame queue, queue multiplier, framing callbacks, work item, MAC addresses, ZLP and alignment flags, and synchronization locks. Exported APIs include setup/register/cleanup helpers, gadget attach/detach, MAC/qmult/ifname accessors, suspend/resume, `gether_connect()`, and `gether_disconnect()`.

## Control Flow
Setup allocates an Ethernet netdev, initializes locks/lists/work, chooses configured or random MAC addresses, sets netdev operations, and registers or returns the netdev. `gether_connect()` enables IN/OUT endpoints, preallocates request pools according to gadget speed and queue multiplier, installs framing callbacks, publishes the USB link under lock, turns carrier on, and starts RX/TX if the netdev is open. RX requests allocate SKBs sized for MTU, protocol header, alignment, and fixed-frame constraints, queue to OUT, unwrap completed frames if needed, validate Ethernet length, and pass packets to `netif_rx()`. TX obtains a request, applies CDC filters and optional wrap framing, handles ZLP policy, queues the IN request, and recycles it in completion. Disconnect clears the active link, drops carrier, disables endpoints, frees request pools, and resets descriptors/callbacks.

## Dependencies
The file depends on Linux netdevice, ethtool, Ethernet address helpers, SKB APIs, workqueues, USB composite endpoint APIs, CDC packet filter constants, and the public `u_ether.h` contract.

## Integration Points
Function drivers provide descriptors, endpoints, optional framing `wrap()`/`unwrap()`, fixed-size bundle settings, and open/close hooks through `struct gether`. Configfs option headers and macros call exported getters/setters to expose MAC, qmult, and ifname attributes.

## Risks
The component intentionally supports one active USB link per netdev; multiple configurations must coordinate sharing. Request freelists can be empty during races with disconnect, so callers must tolerate TX busy/drop paths. RX memory pressure is deferred through work, which can affect throughput. Wrap/unwrap callbacks run under link coordination and must return valid SKBs/lists. Interface-name validation requires exactly one `%d`.

## Test and Build Signals
Build coverage requires USB gadget and networking support. Runtime signals include netdev registration, carrier on/off during USB configuration changes, packet transfer across each Ethernet function type, correct MAC attribute formatting, suspend remote wakeup behavior, and no request leaks after repeated connect/disconnect cycles.
