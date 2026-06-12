# Research: sources/linux/drivers/net/ieee802154/mcr20a.c

## Purpose
SPI driver for the NXP MCR20A IEEE 802.15.4 transceiver. It uses regmap-backed direct and indirect register access, asynchronous SPI message chains for TX/RX/IRQ handling, and implements the mac802154 hardware operations for channel, filters, power, CCA, and promiscuous mode.

## Important APIs/Data Structures
- `struct mcr20a_local` stores SPI device, `ieee802154_hw`, DAR/IAR regmaps, shared SPI buffers, prebuilt TX/RX/IRQ `spi_message` objects, TX skb, and receive buffers.
- `mcr20a_dar_regmap` and `mcr20a_iar_regmap` define register access width, cache policy, readable/writeable/volatile/precious callbacks, and SPI command flags.
- PLL tables, overwrite sequences, TX power table, and ED level array encode radio-specific calibration and supported PHY values.
- `mcr20a_hw_ops` implements the mac802154 entry points.

## Control Flow
Probe validates IRQ, toggles the reset GPIO, allocates `ieee802154_hw`, builds SPI messages, creates DAR/IAR regmaps, fills PHY capabilities, initializes radio registers, requests an initially disabled IRQ, and registers the hardware. `start` enables IRQs, unmasks sequence interrupts, and enters RX sequence; `stop` idles the sequence and disables IRQs. TX first idles the transceiver, writes the packet buffer asynchronously, then starts the TX sequence. IRQ handling reads status registers asynchronously and dispatches RX, TX completion, sequence, and error handling before returning to RX.

## Dependencies
- SPI, GPIO descriptor API, IRQ helpers, regmap over SPI, skb helpers, debug logging, and mac802154/cfg802154.
- Local register definitions from `mcr20a.h`.
- Device-tree compatible `nxp,mcr20a`, IRQ, and `rst_b` GPIO.

## Integration Points
- Registers as an SPI driver and exposes an IEEE 802.15.4 PHY with channels 11-26.
- Uses hardware address filters for short address, PAN ID, long address, and PAN coordinator state.
- Integrates PHY settings through WPAN flags for TX power, CCA ED level, CCA mode, and datagram-only behavior.

## Risks
- The async SPI state machine shares message structures across IRQ, RX, and TX callbacks; a new path must not reuse buffers while a transfer is in flight.
- Register definitions and regmap access masks must stay synchronized with `mcr20a.h`; a wrong readable/writeable classification can break cached or precious interrupt registers.
- CCA ED setter returns success when no matching level is found, which can hide invalid input.
- The visible source has had duplicate-designated-initializer style issues in nearby code in this family before; compile with warnings enabled after editing.

## Test/Build Signals
- Build with SPI, regmap, GPIO, IRQ, and MCR20A IEEE 802.15.4 support enabled.
- Runtime signals include reset GPIO toggling, successful DAR/IAR regmap creation, `mcr20a_phy_init()` success, registered WPAN PHY, IRQ-driven RX/TX completion, and netlink operations for channel, CCA, filters, TX power, and promiscuous mode.
