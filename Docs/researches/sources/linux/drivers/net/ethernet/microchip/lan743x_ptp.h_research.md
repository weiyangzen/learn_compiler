# Research: sources/linux/drivers/net/ethernet/microchip/lan743x_ptp.h

## Purpose
This header defines the LAN743x PTP/GPIO public interface and state layout shared between the PTP implementation and the rest of the LAN743x Ethernet driver.

## Important APIs/Data Structures
It declares GPIO/PTP lifecycle functions, ISR handling, TX timestamp request/release/completion helpers, latency update, and hwtstamp get/set operations. `struct lan743x_gpio` caches GPIO register programming and ownership bitmaps. `struct lan743x_ptp_perout` maps a PTP periodic output to an event channel and GPIO pin. `struct lan743x_extts` records external timestamp flags and last timestamp. `struct lan743x_ptp` owns the PHC registration state, `ptp_clock_info`, pin descriptors, event channel allocation, perout/extts arrays, LED mux state, and TX timestamp queues.

## Control Flow
The header exposes the functions that the core driver calls during GPIO/PTP initialization, netdev open/close, interrupt handling, timestamp request setup, and hwtstamp ioctl handling. It also fixes the maximum count of event channels, periodic outputs, external timestamp channels, and pending TX timestamps, which constrains the implementation's queueing behavior.

## Dependencies
It includes Linux PTP clock and netdevice headers and forward-declares `struct lan743x_adapter`. The implementation relies on LAN743x register definitions from the main driver header, but this header intentionally keeps only the PTP-facing state and prototypes.

## Integration Points
The adapter embeds `struct lan743x_gpio` and `struct lan743x_ptp`. TX queues consult `lan743x_ptp_request_tx_timestamp` before asking hardware for a timestamp. Netdev hwtstamp operations and the common interrupt path call the exported functions declared here.

## Risks
The fixed `LAN743X_PTP_NUMBER_OF_TX_TIMESTAMPS` value is a hard queue limit. The PTP IO counts expose up to eight EXTS channels while classic event channels are only two, so callers must respect per-feature limits. GPIO pins are multiplexed with LEDs on LAN7430, making state restoration important.

## Test/Build Signals
Build signals are successful inclusion from LAN743x sources without circular dependencies. Runtime validation comes from PHC registration, hwtstamp ioctl support, bounded TX timestamp queue behavior, and GPIO/perout/extts operations matching the declared capacities.
