# Research: sources/linux/drivers/staging/most/net/net.c

## Purpose
Implements the MOST networking component, exposing paired MOST asynchronous RX/TX channels as Linux Ethernet devices named `meth%d`. It translates Ethernet frames to MOST MEP or MDP/MAMAC packet formats and converts received MOST buffers back into skbs.

## Important APIs/Data Structures
`struct net_dev_context` binds a MOST interface to one `net_device`, tracks RX/TX `struct net_dev_channel` links, and records whether the device uses MAMAC framing. The component callbacks are in `struct most_component comp`. Netdev operations are `most_nd_open()`, `most_nd_stop()`, `most_nd_start_xmit()`, and `most_nd_set_mac_address()`.

## Control Flow
`most_net_init()` registers the MOST component and configfs subsystem. `comp_probe_channel()` accepts only async channels, allocates the netdev on the first channel, and registers it once the opposite direction is linked. Opening the netdev starts both MOST channels and requests netinfo. TX obtains an MBO, wraps the skb with `skb_to_mamac()` or `skb_to_mep()`, submits it, and frees the skb. RX validates headers, allocates an skb, copies or synthesizes Ethernet headers, and passes the packet to `netif_rx()`.

## Dependencies
Depends on the networking core, etherdevice helpers, MOST core APIs, configfs registration, MBO ownership rules, and HDM netinfo callbacks.

## Integration Points
MOST core calls the component probe/disconnect, TX completion, and RX completion hooks. Userspace sees a normal Ethernet netdev. HDM netinfo updates carrier state and may set the MAC address.

## Risks
The component requires exactly one RX and one TX async channel per interface. MAMAC detection depends on the first four MAC bytes being zero. Buffer sizing and header parsing are fragile protocol contracts. List lifetime is split across a mutex and spinlock, so incorrect disconnect ordering can race with RX/TX completion.

## Test/Build Signals
Build requires `linux/most.h` and networking support. Runtime signals include `meth%d` registration only after both channel directions are configured, successful `ip link set up`, carrier changes from netinfo, TX queue wakeups after MBO completion, and valid RX stats after MOST packet injection.
