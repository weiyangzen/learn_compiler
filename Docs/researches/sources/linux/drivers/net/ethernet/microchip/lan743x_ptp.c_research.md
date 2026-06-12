# Research: sources/linux/drivers/net/ethernet/microchip/lan743x_ptp.c

## Purpose
This file implements LAN743x precision time protocol support: PHC registration, clock read/set/adjust operations, TX hardware timestamp completion, RX/TX timestamp configuration, periodic output, external timestamp capture on PCI11x1x-style PTP IO, GPIO/LED pin mux handling, and ISR/aux-worker processing.

## Important APIs/Data Structures
The main entry points exported to the LAN743x driver are `lan743x_gpio_init`, `lan743x_ptp_init`, `lan743x_ptp_open`, `lan743x_ptp_close`, `lan743x_ptp_isr`, `lan743x_ptp_update_latency`, `lan743x_ptp_request_tx_timestamp`, `lan743x_ptp_unrequest_tx_timestamp`, `lan743x_ptp_tx_timestamp_skb`, and hardware timestamp get/set helpers. `struct lan743x_ptp` stores the `ptp_clock_info`, pin descriptors, event-channel allocation bitmap, perout/extts state, and bounded TX timestamp queues. `struct lan743x_gpio` tracks GPIO ownership and cached register values.

## Control Flow
Initialization sets locks and saved LED mux state. Open resets the PTP block, synchronizes it to CLOCK_TAI, enables PTP interrupts, fills `ptp_clock_info`, and registers the PHC when PTP support is configured. The top-half ISR disables 1588 interrupts and schedules `do_aux_work` for TX timestamp or PTP-IO events. The aux worker drains interrupt status, enqueues hardware TX timestamp records, posts EXTS events, completes pending SKBs, and reenables interrupts. Perout and extts requests enter through `ptpci_enable` and program either classic LAN743x GPIO/event-channel registers or PCI11x1x PTP-IO registers.

## Dependencies
It depends on `lan743x_main.h` for adapter state, CSR accessors, timestamp mode setters, TX timestamp flags, and register definitions. It uses Linux PTP clock, net timestamp, SKB timestamp, PCI, mutex, spinlock, and timespec APIs.

## Integration Points
TX paths reserve timestamp slots before transmission and later call `lan743x_ptp_tx_timestamp_skb`. RX/TX hwtstamp netdev operations call this file to configure timestamping. Link changes call `lan743x_ptp_update_latency`. Device open/close paths register and unregister the PHC and enable/disable PTP interrupts.

## Risks
The TX timestamp queues are small and require callers to honor `lan743x_ptp_request_tx_timestamp`. Perout programming has strict pulse-width constraints and separate behavior for PCI11x1x hardware. GPIO ownership, LED mux restoration, and event-channel allocation are stateful and must stay balanced on error paths. Large time adjustments switch from step commands to full clock set, which may surprise callers expecting monotonic small adjustments.

## Test/Build Signals
Compile coverage requires LAN743x with PTP headers and register definitions. Runtime signals include PHC registration messages, successful `ethtool -T`, hwtstamp ioctl behavior, TX timestamp completion under PTP traffic, perout pin toggling, EXTS event delivery on PCI11x1x, and absence of TX timestamp queue overflow or PTP command timeout logs.
