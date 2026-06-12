# Research: sources/linux/drivers/block/aoe/aoenet.c

## Purpose
This file is the Ethernet transport layer for the AoE driver. It manages the transmit queue and transmitter kthread, filters eligible interfaces, registers an AoE Ethernet packet handler, and dispatches incoming AoE frames to the command engine.

## Important APIs/Data Structures
- Interface-filter state: `aoe_iflist`, `is_aoe_netif()`, `set_aoe_iflist()`.
- Transmit path: `skbtxq`, `txlock`, `txwq`, `tx()`, `aoenet_xmit()`.
- Receive path: `aoenet_rcv()` and packet registration `struct packet_type aoe_pt`.
- Kthread tracking via `struct ktstate kts`.

## Control Flow
- `aoenet_init()` initializes the transmit skb queue and waitqueue, fills the `ktstate`, starts the transmit kthread with `aoe_ktstart()`, and registers the AoE packet type with `dev_add_pack()`.
- Other AoE components call `aoenet_xmit()` with a queue of prepared skbs. This function moves each skb onto the global transmit queue and wakes the transmit kthread.
- The transmit kthread executes `tx()`, which dequeues skbs, calls `dev_queue_xmit()`, warns on drops, and balances interface references with `dev_put()`.
- Incoming Ethernet frames of type `ETH_P_AOE` land in `aoenet_rcv()`. It rejects non-init-net namespaces and disallowed interfaces, ensures the AoE headers are pulled in, ignores non-response or userland-tagged packets, logs AoE error packets, and dispatches:
  - `AOECMD_ATA` to `aoecmd_ata_rsp()`
  - `AOECMD_CFG` to `aoecmd_cfg_rsp()`
  - vendor commands are ignored
- `aoenet_exit()` stops the transmit kthread, purges pending skbs, and unregisters the packet handler.

## Dependencies
- Linux networking stack, `struct net_device`, packet-type registration, and sk_buffs.
- `aoecmd.c` for config and ATA response handling.
- Shared kthread helpers from `aoecmd.c` via `aoe_ktstart()`/`aoe_ktstop()`.

## Integration Points
- `aoechr.c` updates interface selection through `set_aoe_iflist()`.
- `aoecmd.c` sends all protocol traffic through `aoenet_xmit()`.
- Discovery and I/O response processing depend on this file to bridge between Ethernet frames and AoE device state.

## Risks
- The transport is global rather than per-device, so queue pressure or interface misconfiguration affects the whole AoE subsystem.
- `is_aoe_netif()` parses a free-form interface list string at runtime; malformed or incomplete user input can silently exclude expected links.
- Receive processing intentionally ignores packets outside `init_net`, which is correct for this driver model but relevant in containerized/network-namespace environments.

## Test/Build Signals
- `aoe_iflist` module parameter is externally visible and boot-configurable.
- Functional tests include discovery on selected interfaces, successful transmit/receive of AoE frames, and correct behavior when packet drops are induced.
