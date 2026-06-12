# Research: sources/linux/drivers/net/ieee802154/fakelb.c

## Purpose
Deprecated fake loopback IEEE 802.15.4 hardware driver. It creates a configurable number of virtual WPAN PHYs and forwards transmitted frames between active fake radios that share the same page and channel.

## Important APIs/Data Structures
- `struct fakelb_phy` holds an `ieee802154_hw`, current page/channel, suspend state, and list entries for all radios and radios that are up.
- Global `fakelb_phys` tracks allocated fake PHYs under `fakelb_phys_lock`.
- Global `fakelb_ifup_phys` tracks started PHYs under `fakelb_ifup_phys_lock`.
- `fakelb_ops` implements async transmit, ED, channel selection, start/stop, and promiscuous-mode callbacks.

## Control Flow
Module init registers a simple platform device and platform driver. Probe creates `numlbs` fake hardware instances with broad channel masks covering several IEEE 802.15.4 PHY pages, random extended addresses, default channel 13, and promiscuous capability. `start` moves a PHY into the active list; `stop` removes it. Transmit iterates active PHYs, copies the skb to matching page/channel peers, injects each copy with `ieee802154_rx_irqsafe()`, and completes the original transmit.

## Dependencies
- Platform device/driver framework, linked lists, mutexes, rwlocks, skb copy helpers, and `mac802154`/`cfg802154`.
- Module parameter `numlbs` controls legacy fake device count.

## Integration Points
- Registers platform driver/device named `ieee802154fakelb`.
- Integrates with mac802154 as simulated hardware, useful for local packet path testing without a real transceiver.
- Prints a warning directing users to `mac802154_hwsim`, which is the richer replacement in this subset.

## Risks
- It is explicitly deprecated, so new tests should prefer hwsim unless legacy behavior is required.
- Forwarding is all-or-nothing by page/channel and has no configurable topology, path loss, or filtering model.
- List membership relies on balanced start/stop; double stop or unexpected lifecycle changes can corrupt the active list.

## Test/Build Signals
- Build with the fake loopback IEEE 802.15.4 driver enabled.
- Runtime signals are platform probe success, the expected number of WPAN PHYs, active-list changes on interface up/down, and successful frame delivery only between matching page/channel fake radios.
