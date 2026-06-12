# Research: sources/linux/drivers/s390/net/ctcm_main.h

## Purpose

`ctcm_main.h` defines the central data model and constants for the CTCM driver. It describes channel/device state, protocol identifiers, buffer limits, CCW command values, common debug macros, and helper routines shared between the main driver, FSM code, sysfs code, and MPC implementation.

## Important APIs and Data Structures

Important constants include CTC/MPC device names, channel flag bits, protocol IDs (`CTCM_PROTO_*`), buffer limits, timing values, direction constants, and CTC link-level header length. `enum ctcm_channel_types` classifies detected channel hardware.

`struct ctcm_profile` records transmit statistics. `struct channel` is the core per-CCW-channel object, holding CCW/IRB buffers, SKB queues, timers, direction/protocol flags, MPC XID/sweep/discontact state, the channel FSM, netdev pointer, and profiling fields. `struct ctcm_priv` is per-netdev/per-group private data and owns the two channels, device FSM, restart timer, protocol, buffer size, and optional MPC group/XID data.

The header declares `ctcm_open()`, `ctcm_close()`, `ctcm_unpack_skb()`, `ctcm_ch_alloc_buffer()`, `ctcmpc_init_mpc_group()`, and `ctcm_attr_groups`.

## Control Flow

Inline helpers centralize busy handling and buffer allocation checks. `ctcm_clear_busy()` suppresses queue wakeup while an MPC sweep is in progress, while `ctcm_test_and_set_busy()` stops the netdev queue and marks the private busy bit. `ctcm_checkalloc_buffer()` allocates or reallocates the per-channel transfer SKB when missing or when sysfs buffer-size changes marked the channel.

## Dependencies

The file depends on s390 CCW/group headers, Linux SKB and netdevice headers, `fsm.h`, `ctcm_dbug.h`, and `ctcm_mpc.h`. Because `struct channel` embeds MPC protocol fields, the base driver header has a compile-time dependency on MPC structures like `struct th_header` and `struct xid2`.

## Integration Points

All CTCM implementation files include this header. `ctcm_main.c` allocates and frees `struct channel` and `struct ctcm_priv`. `ctcm_fsms.c` mutates the FSMs, timers, queues, and profile counters declared here. `ctcm_sysfs.c` exposes `buffer`, `protocol`, `type`, and `stats` through fields in `ctcm_priv` and `channel`. `ctcm_mpc.c` fills the MPC-only portions of `channel` and `ctcm_priv`.

## Risks

The `struct channel` combines base CTC and MPC-only state, so initialization must keep protocol-specific fields valid before actions use them. Channel flags mix direction and lifecycle bits, making incorrect bit operations a source of misrouting read/write logic. The `IS_MPCDEV()` macro casts `dev->ml_priv`, so callers must only use it after private data is installed.

## Test and Build Signals

Compilation of all CTCM translation units is the main signal that shared type dependencies are intact. Runtime signals include correct channel direction assignment, netdev busy bit behavior during transmit/sweep, buffer reallocation after sysfs changes, and no invalid FSM state caused by stale `struct channel` fields.
