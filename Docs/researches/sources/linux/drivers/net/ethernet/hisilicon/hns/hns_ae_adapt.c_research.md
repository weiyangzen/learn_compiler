# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_ae_adapt.c

## Purpose

This file adapts the DSAF hardware stack to the generic HNAE framework. It allocates HNAE handles from DSAF RCB ring pairs, translates HNAE operations into MAC, DSAF, PPE, and RCB calls, aggregates statistics/register dumps, and registers the DSAF device as an HNAE acceleration engine.

## Important APIs/Data Structures

- `hns_dsaf_ae_init()` initializes the DSAF `hnae_ae_dev`, selects the version-specific IRQ toggling callback, and calls `hnae_ae_register()`.
- `hns_dsaf_ae_uninit()` unregisters the AE.
- `hns_dsaf_ops` is the concrete `struct hnae_ae_ops` callback table exported to HNAE consumers.
- `struct hnae_vf_cb` embeds `struct hnae_handle` and carries the DSAF device, MAC control block, and port index.
- `struct ring_pair_cb` objects from RCB storage are assigned to a VF and exposed as HNAE queues.
- Helper accessors map from an HNAE handle to its `hns_mac_cb`, `dsaf_device`, `hns_ppe_cb`, and base ring-pair array.

## Control Flow

- `hns_ae_get_handle()` allocates a flexible `hnae_vf_cb`, finds a free VF slot by scanning ring-pair ownership flags, assigns queue pointers, records MAC/PHY/media metadata, and returns the embedded handle.
- Queue initialization and teardown call into RCB hardware helpers. Service-port queue teardown resets ring hardware, while debug ports are treated differently.
- Start enables broadcast for VM 0, clears TX/RX interrupts for each queue using v1 or v2 RCB routines, enables rings, waits briefly, then starts the MAC.
- Stop waits for TX FBD cleanup, stops the MAC, disables rings, waits for RX FBD cleanup, and disables broadcast.
- Link adjustment delegates directly on v1. On v2 it disables MAC RX, waits for RCB, PPE, DSAF, and MAC FIFOs to drain, adjusts the MAC, then re-enables RX.
- Address and multicast operations validate port type, then call the MAC/DSAF table helpers.
- Stats and diagnostics aggregate RCB queue data, PPE data, MAC data, and for service ports DSAF data into caller buffers.

## Dependencies

- HNAE framework APIs and structures from `hnae.h`.
- MAC APIs from `hns_dsaf_mac.h`, DSAF APIs from `hns_dsaf_main.h`, and visible PPE/RCB callback names included by this file.
- Kernel Ethernet helpers for address validation and netdevice statistics.
- DSAF version constants (`AE_VERSION_1`, `AE_VERSION_2`) determine interrupt control and flow-drain behavior.

## Integration Points

- HNAE consumers use this file indirectly through `hnae_get_handle()` after `hns_dsaf_ae_init()` registers `hns_dsaf_ops`.
- MAC address, multicast, promisc, MTU, pause, loopback, LED, and link operations are routed from generic HNAE callbacks into MAC and DSAF layers.
- PPE integration provides TSO enable, RSS key/indirection table handling, stats, and register dump data.
- RCB integration provides queue initialization, ring enablement, interrupt control, coalescing, queue stats, and register dumps.

## Risks

- Ring-pair allocation relies on `used_by_vf` flags and linear scanning; incorrect release would leak queue ownership or double-assign queues.
- Some operations assume `handle->qs[0]` exists when reading coalescing state.
- `hns_dsaf_ops` is a static global whose `toggle_ring_irq` member is mutated during AE init according to DSAF version; multiple mixed-version devices would share that table.
- The v2 link-adjust path depends on all drain waits succeeding before changing link registers; timeout handling only re-enables RX and skips adjustment.
- RSS setter accepts `hfunc` but only programs key/table state, relying on the documented fixed Toeplitz hash behavior.

## Test/Build Signals

- Build signal: `hns_dsaf_ops` must satisfy the mandatory callback checks in `hnae_ae_register()`.
- Runtime signal: handle allocation should fail cleanly when all VF ring-pair slots are used and should clear `used_by_vf` on put.
- Link signal: v2 speed/duplex changes should not occur until TX/RX queues and hardware FIFOs drain.
- EtHTool signal: stats string counts, stats values, and register dump lengths must match the aggregated RCB/PPE/MAC/DSAF components.
