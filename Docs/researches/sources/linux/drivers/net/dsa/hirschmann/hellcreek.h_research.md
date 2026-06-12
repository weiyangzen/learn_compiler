# Research: sources/linux/drivers/net/dsa/hirschmann/hellcreek.h

## Purpose
`hellcreek.h` is the shared private header for the Hirschmann Hellcreek DSA driver. It defines switch register offsets and bit fields, constants for CPU/tunnel ports and VLAN membership encoding, per-port and per-device state structures, timestamp state flags, FDB/devlink snapshot structures, and helper macros for delayed-work container conversions.

## Important APIs and data structures
- Register definitions cover module/release IDs, core control/status, port selectors/configuration, counters, FDB access, switch configuration, VLAN programming, feature bits, and TSN time-gated scheduling registers.
- `struct hellcreek_port_hwtstamp` stores per-port timestamp enable/in-progress bits, RX queue, TX timestamp state, and selected `kernel_hwtstamp_config`.
- `struct hellcreek_port` stores per-port VLAN bitmap, port number, PTCFG shadow, ethtool counter accumulation, timestamp state, and taprio delayed work/current schedule.
- `struct hellcreek` stores platform data, DSA/PTP objects, port array, locks, devlink regions, MMIO bases, switch/VLAN shadows, PTP seconds state, LED state, and FDB capacity.
- `struct hellcreek_fdb_entry` and `struct hellcreek_devlink_vlan_entry` model FDB and VLAN state for hardware programming and devlink snapshots.
- Helper macros include `dw_to_hellcreek_port()`.

## Control flow
The header has no standalone runtime flow. Its register constants guide the selector/data-write pattern in `hellcreek.c`, the PTP register access in `hellcreek_ptp.c`, and timestamping state management in `hellcreek_hwtstamp.c`. Its locks divide concurrent access between switch registers (`reg_lock`), VLAN device bitmaps (`vlan_lock`), and PTP/timestamp time state (`ptp_lock`).

## Dependencies
The header depends on Linux bitmap, bitops, device, LED, mutex, platform data for Hirschmann Hellcreek, PTP clock, timecounter, workqueue, DSA, and packet scheduler/taprio definitions.

## Integration points
- Included by all three Hellcreek source files.
- The platform data type comes from `<linux/platform_data/hirschmann-hellcreek.h>`.
- DSA callbacks use `struct hellcreek` as `ds->priv`.
- PTP and hwtstamp code share PTP seconds state, LED class devices, and per-port timestamp queues defined here.
- Devlink region code serializes `struct hellcreek_fdb_entry` and `struct hellcreek_devlink_vlan_entry`.

## Risks
- `TR_EETCMD_EETSEC_MASK` uses `GEMASK(2, 0)`, which appears to be a misspelling of `GENMASK` and would fail compilation if the macro is parsed.
- `HELLCREEK_DEFAULT_MAX_SDU`, private VLAN arithmetic, and membership encodings are hardware-policy constants; mismatch with firmware/hardware revision can cause traffic loss.
- `SKB_PTP_TYPE` is defined in the hwtstamp header using `skb->cb`; users must avoid colliding with other control-buffer users.
- Shadow fields such as `ptcfg`, `swcfg`, and `vidmbrcfg` must be kept synchronized with hardware writes after resets or errors.
- The `hellcreek` struct couples switch, PTP, LED, devlink, and scheduling state; lock ordering between `reg_lock` and `ptp_lock` matters for taprio scheduling.

## Test/build signals
Header build signals come from compiling all Hellcreek objects with PTP, LED, DSA, and taprio enabled. Static validation should catch misspelled macros and structure/API drift. Runtime validation should exercise register selection, FDB/VLAN snapshots, PTP time reads, timestamp queueing, and taprio delayed-work conversions that rely on the structures and macros declared here.
