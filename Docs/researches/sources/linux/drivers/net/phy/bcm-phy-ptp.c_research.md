# Research: sources/linux/drivers/net/phy/bcm-phy-ptp.c

## Purpose

This file implements the Broadcom PHY hardware timestamping and PTP Hardware Clock support used by compatible BCM54xx PHY drivers. It exposes a `mii_timestamper` for packet TX/RX timestamps, registers a PHC through the PTP clock subsystem, and programs Broadcom IEEE 1588 expansion registers for clock reads, time adjustment, per-output pulses, and external timestamp events.

## Important APIs/Data Structures

- `struct bcm_ptp_private` is the per-PHY PTP state: owning `phy_device`, `mii_timestamper`, `ptp_clock`, `ptp_clock_info`, one pin descriptor, mutex, TX timestamp queue, RX/TX timestamp mode state, cached `NSE_CTRL`, pin work, and pin-active flag.
- `struct bcm_ptp_skb_cb` stores per-SKB timeout, sequence id, message type, and discard state inside `skb->cb`.
- `struct bcm_ptp_capture` represents a hardware timestamp capture with sequence id, message type, direction, and `ktime_t`.
- `bcm_ptp_clock_info` wires PHC methods: `gettimex64`, `settime64`, `adjtime`, `adjfine`, `enable`, `verify`, and `do_aux_work`.
- Exported integration APIs are `bcm_ptp_probe()`, `bcm_ptp_config_init()`, and `bcm_ptp_stop()`.

## Control Flow

- `bcm_ptp_probe()` allocates private state, initializes the PTP clock info and pin descriptor, registers the PHC, installs `phydev->mii_ts`, and returns the private handle to the caller.
- `bcm_ptp_config_init()` enables the timestamp block, initializes time-code/NCO/shadow registers, enables TX/RX slices, unmasks timestamp interrupts, and starts with hardware timestamp filters disabled.
- PHC time operations use frame-sync capture. Reads call `bcm_ptp_framesync_ts()` to trigger a CPU frame-sync and read HB timestamp registers; sets and adjustments write `TIME_CODE_*` or NCO frequency/time registers and use shadow-load bits.
- RX timestamping (`bcm_ptp_rxtstamp()`) parses the PTP header and, when configured, consumes an inserted 48-bit or 64-bit timestamp from the packet tail before delivering the skb.
- TX timestamping (`bcm_ptp_txtstamp()`) stores matching PTP packets in `tx_queue`; auxiliary PTP work polls capture registers with `bcm_ptp_get_tstamp()` and matches captures back to queued SKBs.
- Pin control uses delayed work: per-output requests schedule `bcm_ptp_perout_work()`, while external timestamp requests schedule `bcm_ptp_extts_work()` and report `PTP_CLOCK_EXTTS` events.

## Dependencies

- Linux PTP and timestamping APIs: `ptp_clock_kernel.h`, `ptp_classify.h`, `net_tstamp.h`, `mii_timestamper`, and SKB hardware timestamp helpers.
- PHY/MDIO APIs from `<linux/phy.h>` plus Broadcom expansion-register helpers from `bcm-phy-lib.h`.
- Workqueues, mutexes, SKB queues, and unaligned access helpers.

## Integration Points

- `broadcom.c` calls `bcm_ptp_probe()` during BCM54xx probe, `bcm_ptp_config_init()` after normal PHY initialization, and `bcm_ptp_stop()` during suspend.
- The networking stack reaches the file through `phydev->mii_ts` for `SIOCSHWTSTAMP`-style configuration, RX/TX timestamp callbacks, and ethtool timestamp info.
- PTP userspace reaches the PHC through the registered `ptp_clock_info` operations and the single exposed pin.

## Risks

- Hardware register ordering matters: frame-sync disable/restore, shadow-load writes, and read-start/read-end sequences can corrupt time reads or leave capture modes stuck if changed carelessly.
- `skb->cb` is reused for timestamp metadata, so callers must not assume unrelated control-block contents survive timestamping.
- TX timestamp matching depends on sequence id and message type and drops timed-out SKBs; stale queues can leak latency or lose timestamps.
- The pin implementation supports only one pin and cancels/reuses delayed work across PEROUT and EXTTS modes, so concurrent pin reconfiguration is sensitive to mutex coverage.
- RX inserted timestamp formats differ by 48-bit and 64-bit modes; packet tail trimming must stay aligned with the programmed RX filter mode.

## Test/Build Signals

- Build signal: this file must compile with `CONFIG_NETWORK_PHY_TIMESTAMPING`-style timestamp APIs and export symbols consumed by the Broadcom PHY driver.
- Runtime signal: `ethtool -T` on a supported PHY should report a PHC index and hardware TX/RX capabilities.
- Behavioral signal: `SIOCSHWTSTAMP`/netlink hardware timestamp configuration should update TX/RX event modes, and PTP event packets should carry hardware timestamps.
- PHC signal: `phc2sys`, `testptp`, or equivalent PHC tools should exercise gettime, settime, adjtime, adjfine, periodic output, and external timestamp paths.
