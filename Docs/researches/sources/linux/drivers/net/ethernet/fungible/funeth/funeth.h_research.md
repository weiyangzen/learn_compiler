# Research: sources/linux/drivers/net/ethernet/fungible/funeth/funeth.h

## Purpose
Defines the shared private state, constants, queue-set model, virtual-port metadata, and cross-file prototypes for the Fungible Ethernet driver.

## Important APIs/Data Structures
- Constants define admin SQ/CQ sizes, maximum MTU, default SQ/CQ/RQ depths, interrupt coalescing defaults, invalid logical port marker, and pause capability mask.
- `struct fun_vport_info` stores MAC, VLAN, QoS, spoof check, trust, and rate-limit state for virtual ports.
- `struct fun_ethdev` embeds `struct fun_dev` and adds netdev/port/vport arrays, state mutex, and queue allocation metadata.
- `struct fun_qset` groups RX, TX, and XDP queue arrays with counts, starts, depths, and state.
- `struct funeth_priv` is per-netdev state for queues, IRQ xarray, link settings, ethtool ring/coalescing config, hardware timestamps, cumulative stats, RSS, port stats DMA, XDP, devlink port, and kTLS counters.

## Control Flow
The header does not implement behavior, but its fields are the state machine used by the Fungible Ethernet objects listed in the Makefile. Queue replacement, RSS configuration, ethtool settings, devlink port registration, XDP, and kTLS all operate through `struct funeth_priv` and `struct fun_qset`.

## Dependencies
Includes Ethernet UAPI, timestamping, mutex, seqlock, xarray, devlink, and local `fun_dev.h`. It uses HCI-defined Ethernet hash and port capability enums from the core headers.

## Integration Points
Included by `funeth_devlink.c` and expected by `funeth_main.c`, `funeth_rx.c`, `funeth_tx.c`, `funeth_ethtool.c`, and optional `funeth_ktls.c`. It connects the common `funcore` services to netdevice-level Ethernet state.

## Risks
This header is a broad coupling point: changes to queue counts, RSS storage, or link fields affect RX, TX, ethtool, devlink, and TLS code together. RCU annotations on queue pointers must be matched by implementation-side update and dereference discipline. DMA-backed stats and RSS buffers require coherent allocation/free ownership outside this header.

## Test/Build Signals
Build should type-check all funeth objects against these declarations. Runtime signals include successful netdev creation from `fun_ethdev`, queue replacement, RSS table/key configuration, link-state updates under `link_seq`, ethtool ring/coalescing changes, XDP queue setup, devlink port registration, and optional kTLS counter updates.
