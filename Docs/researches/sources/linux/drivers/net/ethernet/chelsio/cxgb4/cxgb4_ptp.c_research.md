# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_ptp.c

## Purpose
This file implements Precision Time Protocol support for Chelsio T5/T6 adapters. It detects PTP event packets, configures firmware timestamp modes, registers a PHC with the Linux PTP subsystem, and services time/frequency adjustment callbacks.

## Important APIs/Data Structures
- `cxgb4_ptp_is_ptp_tx()` and `cxgb4_ptp_is_ptp_rx()` identify IPv4 UDP PTP event traffic on port 319.
- `is_ptp_enabled()` combines per-port enable state, `SKBTX_HW_TSTAMP`, and TX packet classification.
- `cxgb4_ptp_read_hwstamp()` reads MAC TX timestamp registers and completes `skb_tstamp_tx()`.
- `cxgb4_ptprx_timestamping()`, `cxgb4_ptp_txtype()`, and `cxgb4_ptp_redirect_rx_packet()` issue `FW_PTP_CMD` mailbox commands.
- `cxgb4_ptp_clock_info` supplies `adjfine`, `adjtime`, `gettime64`, `settime64`, and unsupported ancillary `enable` callbacks.
- `cxgb4_ptp_init()` and `cxgb4_ptp_stop()` manage PHC registration and stored TX skb cleanup.

## Control Flow
PTP initialization copies a static `ptp_clock_info`, initializes `ptp_lock`, registers the PTP clock, initializes the firmware timer, and sets hardware time to current real time. Time adjustment callbacks translate PTP core requests into firmware commands: small `adjtime` deltas use fine adjustment, while larger deltas use the normal adjust-time command. `gettime` reads the 64-bit hardware sum register pair, and `settime` writes a firmware command with nanoseconds.

For TX timestamps, the transmit path stores a pending skb elsewhere in the adapter. When the timestamp is available, this file reads low/high MAC timestamp registers for the port, attaches the timestamp to the skb, frees the skb, and clears `adapter->ptp_tx_skb` under `ptp_lock`.

## Dependencies
The file depends on Linux PTP, PPS, timestamping, skb, UDP/IP, and netdevice APIs. Driver dependencies include `cxgb4.h`, `t4_hw.h`, `t4_regs.h`, `t4_msg.h`, `t4fw_api.h`, and `cxgb4_ptp.h`.

## Integration Points
It integrates with netdev timestamping configuration, cxgb4 transmit and receive paths, adapter registration/removal, firmware mailbox access, and MAC register access. `cxgb4_ptp_redirect_rx_packet()` binds PTP RX delivery to the first Ethernet response queue for a port.

## Risks
Packet classifiers assume IPv4 UDP layout and direct header availability; malformed or non-linear skb handling must be guaranteed by callers. `cxgb4_ptp_read_hwstamp()` assumes `adapter->ptp_tx_skb` is valid. Stop path frees a pending skb without taking `ptp_lock`, so ordering with TX completion paths matters. Firmware command failures are logged but often leave higher-level timestamp mode state to callers.

## Test/Build Signals
Build coverage requires PTP clock kernel APIs and firmware PTP command definitions. Runtime signals include successful PHC registration, `phc2sys`/`ptp4l` clock reads and adjustments, TX timestamp completion without skb leaks, and RX timestamp mode changes succeeding through mailbox commands.
