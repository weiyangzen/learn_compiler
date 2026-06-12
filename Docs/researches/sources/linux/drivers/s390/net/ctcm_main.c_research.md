# Research: sources/linux/drivers/s390/net/ctcm_main.c

## Purpose

`ctcm_main.c` is the main s390 CTCM network driver implementation. It registers the CCW and CCW-group drivers, creates grouped read/write channel devices, allocates net devices, handles channel interrupts, performs base CTC and MPC transmit paths, unpacks base CTC receives, and manages module load/unload.

## Important APIs and Data Structures

Global state includes `ctcm_root_dev` and the linked list `channels`. Important functions are `ctcm_unpack_skb()`, `ctcm_ch_alloc_buffer()`, `ctcm_open()`, `ctcm_close()`, `ctcm_irq_handler()`, `ctcm_probe_device()`, `ctcm_new_device()`, `ctcm_shutdown_device()`, `ctcm_remove_device()`, `ctcm_init()`, and `ctcm_exit()`.

The file operates on `struct channel`, `struct ctcm_priv`, `struct ll_header`, and `struct mpc_group` from the local headers. It defines the `net_device_ops` for base CTC and MPC variants and registers CCW device IDs for 3088 channel devices.

## Control Flow

Module initialization registers debug views, creates the root device, registers the CCW driver, attaches driver attributes, and registers the CCW-group driver. A group is created through the driver `group` attribute, probed with private data, brought online by creating two channels, setting both CCW devices online, allocating a netdev, assigning read/write channels, and registering the netdev.

Transmit through `ctcm_tx()` checks SKB headroom and device state, marks the device busy, prepends the CTC link header and block length, then starts a CCW write. `ctcmpc_tx()` performs MPC-specific TH/PDU headroom handling, group-state validation, and calls `ctcmpc_transmit_skb()`. Receive interrupt data for base CTC is unpacked in `ctcm_unpack_skb()` by walking link-level headers and handing copied packets to `netif_rx()`.

The IRQ handler copies the IRB, maps subchannel/device status and sense bytes into FSM events, and lets `ctcm_fsms.c` perform the state-specific action. Shutdown unregisters the netdev, frees FSMs and MPC group state, removes channels, and offlines both CCW devices.

## Dependencies

This file depends on `ctcm_fsms.h`, `ctcm_main.h`, and indirectly `ctcm_mpc.h` and `fsm.h`. It uses s390 CCW/group APIs, root devices, `net_device` APIs, SKB allocation/copying, tasklets for MPC, IDAL/normalized CDA helpers, and the local debug framework from `ctcm_dbug.h`.

## Integration Points

`ctcm_fsms.c` supplies the FSM tables used by `add_channel()` and `ctcm_init_netdevice()`, and receives all IRQ-derived events from this file. `ctcm_mpc.c` supplies MPC group allocation, bottom-half handling, and sweep/discontact helpers used by MPC setup and transmit. `ctcm_sysfs.c` exposes attributes through the `ctcm_attr_groups` referenced by this file's `ctcm_devtype`.

## Risks

Channel allocation and cleanup have many partial-failure exits, so leaks or stale `CHANNEL_FLAGS_INUSE` state are a risk when modifying setup. SKB ownership is complex in both transmit paths, especially when normalized CDA setup fails and data is copied into `trans_skb`. IRQ event mapping is central to correctness; a missed status or unit-check path can leave timers running or channels stuck. MPC and non-MPC paths share channel structures but require different CCW counts, timers, tasklets, and headers.

## Test and Build Signals

Build signals include successful module compilation and symbol resolution for FSM and MPC helpers. Runtime signals include successful `ctcm_init()` registration, creation of a two-device CCW group through the driver `group` attribute, netdev registration with expected MTU/header lengths, IRQ-driven transition to running state, successful packet TX/RX counters, and clean unload without active channels or tasklets.
