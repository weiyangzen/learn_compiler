# Research: sources/linux/net/core/timestamping.c

## Purpose

`timestamping.c` supports PHY-level PTP hardware timestamping for skbs. It decides whether a packet should be handed to a PHY/MII timestamper for transmit timestamp cloning or receive timestamp deferral.

## Important APIs/Data Structures

The exported APIs are `skb_clone_tx_timestamp` and `skb_defer_rx_timestamp`. The local helper `classify` returns a PTP class using `ptp_classify_raw` only when the skb has a device, the device has a PHY, and the PHY has an MII timestamper.

Important structures include `struct sk_buff`, `struct hwtstamp_provider`, `struct phy_device`, and `struct mii_timestamper`. The code uses `skb->dev`, `skb->sk`, `skb->dev->hwprov`, `skb->dev->phydev`, and the timestamper callbacks `txtstamp` and `rxtstamp`.

## Control Flow

`skb_clone_tx_timestamp` first requires both a socket and output device. Under RCU it checks whether the device has a hardware timestamp provider. If the provider exists, it must be PHYLIB-sourced and have a PHY device; otherwise the legacy/default PHY timestamp path is considered only when `phy_is_default_hwtstamp` accepts the device PHY. After RCU lookup, the skb is classified as PTP. Non-PTP packets are ignored. If the PHY timestamper has a transmit callback, the function clones the skb with socket ownership and submits the clone to `mii_ts->txtstamp`.

`skb_defer_rx_timestamp` follows the same provider/PHY selection logic for receive. It requires enough headroom to push an Ethernet header, temporarily pushes `ETH_HLEN`, classifies the raw packet, pulls the header back, and, for PTP packets, calls `mii_ts->rxtstamp` when present. The boolean return tells the caller whether receive timestamping was deferred to the PHY timestamper.

## Dependencies

The file depends on PHYLIB hardware timestamp provider state, PTP packet classification, skb cloning/headroom manipulation, errqueue timestamp delivery expectations, and RCU protection around `dev->hwprov`.

## Integration Points

Transmit paths can call `skb_clone_tx_timestamp` before completion to hand a clone to the PHY timestamping layer. Receive paths can call `skb_defer_rx_timestamp` when a PHY may asynchronously timestamp the packet. Timestamp results ultimately interact with socket timestamping and error-queue delivery handled elsewhere in the socket core.

## Risks

The main risks are stale device/PHY provider pointers, incorrect skb headroom assumptions, and skb clone ownership. The RCU section protects pointer selection but the callbacks are invoked after leaving it, so provider lifetime rules must guarantee safety. Temporarily pushing and pulling `ETH_HLEN` must leave skb state exactly as found. TX cloning must fail quietly under memory pressure without disrupting normal transmit.

## Test/Build Signals

Build coverage depends on network PHY timestamping support. Runtime signals include PTP packets being classified and handed to `txtstamp`/`rxtstamp`, non-PTP packets returning false or doing nothing, fallback behavior when `hwprov` is absent but default PHY timestamping is enabled, and no skb corruption after RX classification push/pull.
