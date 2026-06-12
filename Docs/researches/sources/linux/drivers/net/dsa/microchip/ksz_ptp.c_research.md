# Research: sources/linux/drivers/net/dsa/microchip/ksz_ptp.c

## Purpose
`ksz_ptp.c` implements hardware timestamping and PTP hardware clock support for PTP-capable Microchip KSZ/LAN switches. It registers a PHC, supports get/set/adjust time, periodic output on PTP GPIO pins, RX/TX timestamp handling for DSA taggers, and nested IRQ handling for per-port TX timestamp messages.

## Important APIs/Data Structures
- PHC callbacks are installed in `struct ptp_clock_info`: `ksz_ptp_gettime()`, `ksz_ptp_settime()`, `ksz_ptp_adjfine()`, `ksz_ptp_adjtime()`, `ksz_ptp_do_aux_work()`, `ksz_ptp_enable()`, and `ksz_ptp_verify_pin()`.
- DSA timestamp APIs: `ksz_get_ts_info()`, `ksz_hwtstamp_get()`, `ksz_hwtstamp_set()`, `ksz_port_txtstamp()`, `ksz_port_deferred_xmit()`, and `ksz_port_rxtstamp()`.
- Lifecycle APIs: `ksz_ptp_clock_register()`, `ksz_ptp_clock_unregister()`, `ksz_ptp_irq_setup()`, and `ksz_ptp_irq_free()`.
- `struct ksz_ptp_data` stores PHC capabilities, clock handle, PTP pin descriptors, lock state, cached full clock time, TOU/perout mode, first target time, and period.
- Per-port timestamp state lives in `struct ksz_port`: hardware timestamp config, RX/TX enable flags, PTP IRQ domain, three message IRQ descriptors, completion, and cached TX timestamp.

## Control Flow
`ksz_ptp_clock_register()` initializes locks and PHC capabilities, starts the hardware clock, configures PTP message mode for P2P/802.1AS behavior, creates pin descriptors, and registers the PHC. `ksz_ptp_clock_unregister()` unregisters it.

Hardware timestamp configuration flows through `ksz_hwtstamp_set()`. It validates TX/RX modes, enables the needed per-message IRQ bits, updates one-step/two-step behavior, and calls `ksz_ptp_enable_mode()`, which enables the switch PTP block and tells the KSZ tagger whether hardware timestamp state is active.

RX timestamping reconstructs full time from partial tag timestamps using the cached PHC time. TX timestamping clones qualifying PTP packets, defers transmit through the tagger work path, waits for the matching message IRQ completion, and completes the skb timestamp. One-step P2P correction-field behavior is handled for PDelay messages.

PHC get/set/adjust functions serialize hardware access through `ptp_data->lock`. A periodic worker refreshes `clock_time` once per second for timestamp reconstruction. Perout requests program trigger output units, optional LAN937x PTP GPIO LED muxing, pulse width, cycle width, and target time; time changes restart active perout with a guard window.

PTP IRQ setup creates a per-port nested IRQ domain for sync, xdelay request, and pdelay response timestamps. The parent PTP interrupt reads and clears status, then dispatches nested message IRQs. Message IRQ handlers read the timestamp register, reconstruct full time, and complete the pending TX timestamp.

## Dependencies
- Linux PTP clock, hwtstamp, skb timestamp, PTP packet classification, IRQ domain, and DSA tagger infrastructure.
- Local `ksz_common.h`, `ksz_ptp.h`, and `ksz_ptp_reg.h` for device state and register fields.
- DSA tagger callbacks via `ksz_tagger_data()`, including `hwtstamp_set_state()` and `ksz_deferred_xmit_work`/`KSZ_SKB_CB` data paths.
- Common register helpers and chip classifiers, especially `is_lan937x()`.

## Integration Points
- `ksz_common.c` registers/unregisters the PHC during switch setup/teardown for `ptp_capable` chips.
- `ksz_common.c` installs PTP DSA callbacks and invokes `ksz_ptp_irq_setup()` per user port when the switch has an IRQ.
- `ksz_connect_tag_protocol()` routes suitable tag protocols to `ksz_port_deferred_xmit()`.
- `ksz_ptp.h` provides stubs when PTP support is disabled, allowing common code to compile without this implementation.

## Risks
- Timestamp reconstruction depends on the periodic cached clock time and assumes partial timestamps can be resolved within a four-second window; stale `clock_time` can produce wrong seconds.
- TX timestamp completion has a fixed timeout and depends on IRQ delivery, correct message type enablement, and tagger clone handling.
- Perout programming has hardware limits: 32-bit seconds, cycle-width field width, pulse width alignment to four nanoseconds, and a maximum pulse width near 125 ms.
- IRQ mask semantics are inverted relative to naming (`masked` bits are written to the enable register), so changes to IRQ logic need careful review.
- `ksz_ptp_clock_unregister()` unregisters but does not clear `ptp_data->clock`, so callers must avoid double unregister.
- LAN937x-specific GPIO/LED muxing for PTP output adds chip-family side effects outside the generic PTP block.

## Test/Build Signals
- Build with `CONFIG_NET_DSA_MICROCHIP_KSZ_PTP=y/m` validates all DSA and PTP callback signatures; build without it validates the stubs in `ksz_ptp.h`.
- Runtime tests should include `ethtool -T`, `SIOCSHWTSTAMP`/netlink hwtstamp configuration, RX event timestamps, TX two-step timestamps on LAN937x, one-step P2P correction behavior, PHC get/set/adjfine/adjtime, perout enable/disable, and interrupt-driven TX timestamp completion.
- Useful failure signals include missing PHC index, timeout waiting for TX timestamp completion, PTP trigger unit error logs, and no PTP enable bit when timestamping is configured.
