# Research: sources/linux/drivers/net/phy/mscc/mscc_ptp.c

## Purpose

This file implements hardware timestamping and PHC support for VSC8584-class PHYs. It configures the PHY 1588 processor, exposes `mii_timestamper` callbacks for RX/TX timestamping, registers a PTP clock, handles timestamp FIFO interrupts, and maintains link-speed-dependent latency settings.

## Important APIs and Data Structures

- `vsc85xx_ts_read_csr()` and `vsc85xx_ts_write_csr()` are the 32-bit timestamp CSR accessors. They choose ingress, egress, or processor blocks based on base-port mapping and use the 1588 BIU registers.
- `struct vsc85xx_ptp` stores the PHY pointer, registered `ptp_clock`, clock capabilities, TX timestamp queue, selected TX/RX timestamp modes, and configured flag.
- `struct vsc85xx_ptphdr` and `struct vsc85xx_ts_fifo` describe PTP packet headers and egress timestamp FIFO entries.
- `vsc85xx_clk_caps` exposes PHC operations: `adjtime`, `adjfine`, `gettime64`, `settime64`, and `do_aux_work`.
- `vsc8531_private` supplies timestamp locks, PHC lock, `mii_timestamper`, RX SKB queue, load/save GPIO, base timestamp address, and `ptp` state.

## Control Flow

Probe-time setup enters through `vsc8584_ptp_probe_once()` for package-shared GPIO lock initialization and `vsc8584_ptp_probe()` for per-port PTP allocation, queue initialization, optional load-save GPIO acquisition, `mii_timestamper` hook assignment, and PTP clock registration.

Hardware initialization enters through `vsc8584_ptp_init()`, which gates supported PHY IDs and calls `__vsc8584_init_ptp()`. That sequence configures the external/input clock once per timestamp base, disables predictors, sets LTC clock and sequence values, configures FIFO depths and n-phase sampler calibration, sets rewriter flags and fractional-ns mode, initializes signature extraction, configures FIFO threshold/signature size, sets interface mode/bypass, clears comparator flows, sets strict analyzer matching, initializes Ethernet/IP/PTP comparators, and sets initial latency values.

`vsc85xx_hwtstamp_set()` validates requested TX/RX timestamp modes, disables predictors, bypasses unused ingress/egress blocks, resets the FIFO, reprograms analyzer flows for L2 or L4 PTP, then re-enables predictors. TX timestamping queues eligible SKBs and completes them when `vsc8584_handle_ts_interrupt()` sees a FIFO-add interrupt and `vsc85xx_get_tx_ts()` matches FIFO signatures to queued SKBs. RX timestamping reads nanoseconds written into the packet reserved field, queues the SKB, and a PTP worker combines it with current seconds from the PHC.

## Dependencies

The file depends on Linux PHY/MDIO helpers, GPIO descriptors, PTP clock APIs, `mii_timestamper`, SKB queues, IPv4/UDP parsing, and unaligned access helpers. It uses `mscc.h` for private state and base register helpers and `mscc_ptp.h` for the timestamp register map, PTP command constants, and PTP/FIFO structs. It also depends on `mscc_main.c` for base address discovery and package setup before PTP probe/init.

## Integration Points

- `mscc_main.c` calls `vsc8584_ptp_probe_once()`, `vsc8584_ptp_probe()`, `vsc8584_ptp_init()`, `vsc8584_ptp_deinit()`, `vsc8584_config_ts_intr()`, `vsc8584_handle_ts_interrupt()`, and `vsc85xx_link_change_notify()`.
- The kernel timestamping stack calls through `phydev->mii_ts` into `vsc85xx_hwtstamp_set()`, `vsc85xx_hwtstamp_get()`, `vsc85xx_ts_info()`, `vsc85xx_txtstamp()`, and `vsc85xx_rxtstamp()`.
- The PHC core calls the `ptp_clock_info` operations for time reads, time setting, fine adjustment, offset adjustment, and auxiliary work.
- MACsec integration is compile-time-sensitive: FIFO depths and latency tables switch to MACsec values when `CONFIG_MACSEC` is enabled.

## Risks

- RX timestamp reconstruction keeps only nanoseconds from the packet and uses current PHC seconds; packets around a second rollover are adjusted heuristically.
- TX timestamp matching depends on a 16-byte signature derived from sequence ID, domain, message type, destination MAC, and padding bytes; malformed or unexpected PTP frames are dropped from the queue.
- Timestamp CSR read/write loops are bounded by `BIU_ADDR_CNT_MAX` but do not consistently return errors if the hardware command never completes.
- `vsc8584_ptp_deinit()` assumes `vsc8531->ptp` exists for supported remove paths.
- MACsec latency selection is based on compile-time `CONFIG_MACSEC`, not on whether a SecY is currently active.

## Test and Build Signals

Build coverage should include `CONFIG_NETWORK_PHY_TIMESTAMPING`, PTP clock support, GPIO support, and both MACsec and non-MACsec builds. Runtime validation should cover PTP clock registration, `ethtool -T` reporting, hwtstamp configuration for off/L2/L4 and one-step/two-step TX modes, TX FIFO interrupt completion, FIFO overflow recovery, RX timestamp delivery, link speed changes at 10/100/1000 Mbps, PHC get/set/adjfine/adjtime operations, and driver removal queue purging.
