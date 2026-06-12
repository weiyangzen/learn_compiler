# Research: sources/linux/drivers/net/phy/microchip_rds_ptp.c

## Purpose

This file implements Microchip RDS PTP hardware timestamping and PHC support for PHYs that expose a RDS PTP/TSU block. It registers a PTP hardware clock, wires `phydev->mii_ts`, configures packet classifiers, handles timestamp FIFOs and interrupts, and supports one periodic output pin.

## Important APIs/Data Structures

- `mchp_rds_ptp_probe()` allocates and initializes `struct mchp_rds_ptp_clock`, registers `ptp_clock_info`, initializes skb queues and locks, installs `mii_timestamper` callbacks, enables default timestamping, and programs the hardware.
- `mchp_rds_ptp_ltc_gettime64()`, `settime64()`, `adjtime()`, and `adjfine()` implement PHC reads, loads, steps, and frequency adjustment.
- `mchp_rds_ptp_hwtstamp_set()` maps kernel timestamp configuration to hardware classifier registers and flushes queues/state when filters change.
- `mchp_rds_ptp_txtstamp()` and `mchp_rds_ptp_rxtstamp()` queue PTP skbs until matching hardware timestamps arrive.
- `mchp_rds_ptp_handle_interrupt()` drains RX/TX timestamp FIFOs and flushes overflowed FIFOs.

## Control Flow

Probe allocates pin descriptors, registers a PHC, initializes software queues, assigns `phydev->mii_ts`, and calls `mchp_rds_ptp_init()` to disable/reset hardware, set standalone mode and reference-clock configuration, clear classifiers, enable TSU, and enable PTP. Hardware timestamp configuration later writes parse-layer, timestamp-enable, version, and one-step settings.

On TX, eligible skbs are marked `SKBTX_IN_PROGRESS` and stored in `tx_queue`; the TX interrupt reads egress time and message header sequence id, finds the matching skb, and completes the timestamp. On RX, either the skb arrives before the timestamp or the timestamp arrives first; the driver keeps both a skb queue and an RX timestamp list, matches by PTP sequence id, stamps the skb, and injects it with `netif_rx()`.

PHC reads latch current LTC registers with `CLOCK_READ`; sets write seconds/nanoseconds and issue `CLOCK_LOAD`; small time adjustments use hardware second/nanosecond step registers, while adjustments beyond about ten seconds fall back to settime. Periodic output validates the configured pin, chooses a supported pulse width, writes target and reload registers, and updates target time after PHC steps.

## Dependencies

The implementation depends on phylib MMD accessors, the Linux PTP clock subsystem, `struct mii_timestamper`, skb timestamp APIs, PTP packet parsing/classification, `netif_rx()`, mutexes, spinlocks, and the register definitions in `microchip_rds_ptp.h`.

## Integration Points

`microchip_t1.c` calls `mchp_rds_ptp_probe()` from LAN887x initialization, sets the event pin for periodic output, configures top-level P1588 interrupt masking via `mchp_rds_ptp_top_config_intr()`, and delegates P1588 interrupt handling to `mchp_rds_ptp_handle_interrupt()`. Userspace sees the result through PHC devices, `SIOCSHWTSTAMP`/netlink hwtstamp configuration, `ethtool -T`, TX timestamp completion, and RX hardware timestamps.

## Risks

Sequence-id-only skb matching can mis-associate timestamps if stale queues are not flushed or multiple matching PTP packets overlap. RX matching calls `skb_push()` before classification and must restore packet layout correctly on all paths. Interrupt handling loops until status bits clear, so hardware status semantics matter for avoiding missed timestamps or long IRQ work. PHC adjustment code has corner cases around negative nanosecond steps and the explicit ten-second fallback. Probe registers the PTP clock before full hardware initialization, so failures after registration need careful lifetime consideration.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_MICROCHIP_PHY_RDS_PTP` and exported GPL symbols resolved by the LAN887x driver. Runtime signals include a PHC index in `ethtool -T`, successful hwtstamp filter changes, valid TX/RX timestamps on PTPv2 event packets, correct interrupt clearing under timestamp load, and periodic output accepted only on the configured event pin.
