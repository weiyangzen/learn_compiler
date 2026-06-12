# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_ptp.c

## Purpose

This file implements PTP hardware clock support and hardware timestamping for SJA1105/SJA1110 switches. It registers the PHC, handles time get/set/adjust operations, configures per-port TX/RX timestamping, reconstructs partial timestamps, supports periodic output and external timestamp polling on the PTP_CLK pin, and completes TX/RX SKB timestamps.

## Important APIs/Data Structures

- `enum sja1105_ptp_clk_mode` selects set versus add mode for writes to `PTPCLKVAL`.
- `struct sja1105_ptp_cmd` is packed into the PTP control register by `sja1105et_ptp_cmd_packing()` or `sja1105pqrs_ptp_cmd_packing()`.
- `struct sja1105_ptp_data` stores the PHC capabilities, registered clock, command shadow, lock, external timestamp timer state, and SKB queues.
- Public DSA-facing functions include `sja1105_hwtstamp_get/set()`, `sja1105_get_ts_info()`, `sja1105_port_rxtstamp()`, and `sja1105_port_txtstamp()`.
- `sja1105_ptp_clock_register()` and `sja1105_ptp_clock_unregister()` manage PHC lifetime.

## Control Flow

- Registration initializes PTP clock capabilities, SKB queues, command defaults, timer, then resets the hardware PTP clock.
- PHC get/set/adjtime/adjfine operations lock `ptp_data->lock`, access PTP registers over SPI, and notify TAS helpers when frequency or time changes affect scheduled traffic.
- RX timestamping on SJA1105 queues SKBs for `do_aux_work`, reads the full clock later, reconstructs the partial MAC timestamp, and reinjects the packet. SJA1110 RX timestamps are already full-width enough to complete inline.
- TX timestamping clones eligible SKBs. SJA1105 management-route TX polls per-port egress timestamp registers and reconstructs the timestamp; SJA1110 queues cloned SKBs by timestamp ID and completes them when metadata frames arrive.
- Periodic output configures PTP_CLK pin direction, start time, and duration registers, then starts or stops the pin via PTP control command. External timestamping switches the pin to input and polls `PTPSYNCTS` with a timer because there is no interrupt/FIFO.

## Dependencies

- Includes Linux SPI headers and `sja1105.h` for private state, register descriptors, SPI helpers, TAS hooks, and SKB control block fields.
- Uses PTP core APIs: `ptp_clock_register`, `ptp_clock_event`, `ptp_schedule_worker`, `ptp_cancel_worker_sync`, and `struct ptp_clock_info`.
- Uses kernel SKB timestamp APIs, timers, mutexes, and ktime/timespec conversion helpers.
- Uses dynamic configuration for AVB parameter changes when switching the PTP_CLK pin function.

## Integration Points

- `sja1105_main.c` registers/unregisters the PHC during DSA setup/teardown and calls low-level `__sja1105_ptp_*()` helpers during static config reload to preserve time across reset.
- DSA switch ops in `sja1105_main.c` expose timestamp get/set, RX timestamp deferral, and TX timestamp cloning through functions implemented here.
- `sja1105_main.c` calls `sja1105_ptp_txtstamp_skb()` after management-route transmission on SJA1105.
- The SJA1110 tagger metadata handler calls `sja1110_process_meta_tstamp()` to complete queued TX timestamp clones.

## Risks

- Partial timestamp reconstruction must happen within the wrap interval: about 0.135 seconds on E/T 24-bit timestamps and about 34.35 seconds on 32-bit variants.
- TX timestamp clone ownership differs by chip generation; missing metadata or failed polling must free the clone to avoid leaks.
- PTP register access must hold `ptp_data->lock` for operations that modify or read PHC state in relation to other PTP operations.
- External timestamp polling can miss events above the low polling rate because hardware has no FIFO or interrupt.
- Static config reloads reset the switch and PHC, so the time preservation path in main must coordinate correctly with these low-level helpers.

## Test/Build Signals

- Build signal: this file is compiled only when `CONFIG_NET_DSA_SJA1105_PTP` enables the non-stub declarations from `sja1105_ptp.h`.
- Runtime signal: `ethtool -T` should show hardware TX/RX timestamping and a valid PHC index after PHC registration.
- Runtime signal: `SIOCSHWTSTAMP`/netlink hwtstamp configuration should toggle `priv->hwts_tx_en` and `priv->hwts_rx_en` per port.
- Hardware signal: `phc2sys`, `testptp`, PTP event RX, management-route TX timestamps, SJA1110 metadata timestamps, periodic output, and external timestamp polling exercise the major control paths.
