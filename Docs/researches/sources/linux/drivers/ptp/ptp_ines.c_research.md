# Research: sources/linux/drivers/ptp/ptp_ines.c

## Purpose

This file implements the ZHAW InES PTP timestamping controller as an MII timestamping provider. It does not register a standalone PHC; instead it exposes per-port `struct mii_timestamper` callbacks so PHY/MAC drivers can obtain hardware TX/RX timestamps from the InES IP block.

## Important APIs/Data Structures

- `struct ines_clock` owns the mapped global register block, three `struct ines_port` instances, the OF node, and the global list linkage used by channel lookup.
- `struct ines_port` contains per-port registers, a `mii_timestamper`, timestamp enable flags, delayed TX work, one pending TX skb, and RX timestamp event/pool lists protected by `port->lock`.
- `struct ines_timestamp` is the decoded FIFO entry used to match hardware timestamps back to PTP packets by message type, clock identity, port number, and sequence ID.
- `ines_ctrl` is the `struct mii_timestamping_ctrl` registered with `register_mii_tstamp_controller()`.
- The main exported integration surface is the `mii_timestamper` callbacks: `hwtstamp_get`, `hwtstamp_set`, `rxtstamp`, `txtstamp`, `link_state`, and `ts_info`.

## Control Flow

- Platform probe maps the register resource, allocates an `ines_clock`, initializes all three ports, registers the MII timestamping controller, then adds the clock to the global `ines_clocks` list.
- Channel probe validates the requested port index, finds the matching `ines_clock` by OF node, fills the `mii_timestamper` callback table, and returns the selected port's timestamper.
- `ines_hwtstamp_set()` translates Linux hwtstamp config into IP register bits, including optional one-step peer-delay mode and PTPv2 event RX filtering.
- RX processing calls `ines_find_rxts()`, drains the RX FIFO into the per-port event list with `ines_rxfifo_read()`, expires stale events, matches packet metadata, and injects the skb with a hardware timestamp via `netif_rx()`.
- TX processing stores one pending skb, schedules delayed work, drains the TX FIFO in `ines_find_txts()`, and completes the skb timestamp using `skb_complete_tx_timestamp()`.
- Remove unregisters the MII timestamp controller, removes the clock from the global list, cancels delayed TX work, and frees the clock.

## Dependencies

- Kernel networking timestamp APIs: `mii_timestamper`, `kernel_hwtstamp_config`, skb hardware timestamp helpers, and `netif_rx()`.
- PTP packet parsing helpers from `ptp_classify.h`, including `ptp_classify_raw()`, `ptp_parse_header()`, and `ptp_get_msgtype()`.
- OF/platform infrastructure for resource mapping and compatible matching on `ines,ptp-ctrl`.
- Workqueues, spinlocks, jiffies timeouts, and kernel list management for asynchronous timestamp matching.

## Integration Points

- PHY/MAC drivers discover per-port timestampers through the MII timestamping controller rather than by directly calling this file.
- Userspace controls behavior indirectly through network hwtstamp configuration and ethtool timestamp-info queries.
- Link speed updates from the PHY feed `ines_link_state()`, which programs the hardware port speed field.
- PTP packet structure is part of the matching contract: unsupported PTPv1 classes and mismatched identity/sequence fields cause timestamps to be ignored.

## Risks

- RX and TX FIFO draining assumes a specific hardware read order and read-position value; unexpected FIFO state drops timestamps and logs errors.
- Only one pending TX skb is retained per port. A new TX timestamp request replaces and frees the previous pending skb if it has not completed.
- The timestamp event pool is bounded to `INES_MAX_EVENTS`; a full pool causes RX FIFO processing to fail.
- Matching depends on packet classification and parsed PTP headers; malformed, VLAN-transformed, or unsupported packets can leave FIFO events unmatched until expiry.
- The global clock list is protected by a mutex, while per-port timestamp state uses spinlocks; cleanup must cancel delayed work before freeing port state.

## Test/Build Signals

- Build signal: the file depends on `CONFIG_NETWORK_PHY_TIMESTAMPING` style MII timestamping APIs, platform OF support, and PTP classifier helpers being available.
- Probe signal: a device-tree node compatible with `ines,ptp-ctrl` should map registers and register an MII timestamping controller.
- Runtime signal: `ethtool -T` through the attached netdev should report PTPv2 event RX support and TX off/on/one-step modes.
- Behavior signal: enabling RX/TX hwtstamp and sending PTPv2 Sync, Delay_Req, Pdelay_Req, or Pdelay_Resp packets should produce skb hardware timestamps.
- Failure signal: logs about unexpected read positions, empty event pools, FIFO unexpectedly empty, or message identity mismatches point to FIFO or packet-matching issues.
