# Research: sources/linux/drivers/net/ethernet/sfc/falcon/falcon.c

## Purpose

`falcon.c` is the SFC4000/Falcon NIC-specific implementation layer for the Solarflare `sfc/falcon` Ethernet driver. It binds Falcon A1 and B0 revisions into `struct ef4_nic_type`, supplies NIC probe/remove/init/reset/monitor/statistics operations, manages MAC/XAUI state, reads board/NVRAM configuration through Falcon SPI, exposes optional MTD partitions, and provides revision-specific interrupt and RSS helpers.

## Important APIs and Data Structures

- `falcon_a1_nic_type` and `falcon_b0_nic_type` are the main integration tables. They connect the generic driver to Falcon-specific operations and to shared Falcon-architecture queue/event/filter functions from `farch.c`.
- `falcon_stat_desc[]` and `falcon_stat_mask[]` describe XMAC DMA counters plus software-derived counters used by `falcon_update_nic_stats()`.
- `struct falcon_nvconfig`, `struct falcon_nvconfig_board_v2`, and `struct falcon_nvconfig_board_v3` describe the non-volatile configuration layout at `FALCON_NVCONFIG_OFFSET`.
- `struct falcon_spi_device` instances in `struct falcon_nic_data` are initialized from boot straps or NVRAM and drive `falcon_spi_cmd()`, `falcon_spi_read()`, and optional MTD read/write/erase paths.
- The I2C bit-bang adapter uses `falcon_setsda()`, `falcon_setscl()`, `falcon_getsda()`, and `falcon_getscl()` through `falcon_i2c_bit_operations`.
- MAC and PHY integration is through `falcon_probe_port()`, which selects `falcon_sfx7101_phy_ops`, `falcon_qt202x_phy_ops`, or `falcon_txc_phy_ops`, and installs `falcon_mdio_read()`/`falcon_mdio_write()` into `efx->mdio`.

## Control Flow

Probe starts in `falcon_probe_nic()`. It allocates Falcon private NIC data, rejects unsupported FPGA/A0/1G/PCI-X configurations, finds the secondary function on A1, performs an all-hardware reset, allocates the interrupt status DMA buffer, probes SPI devices, reads NVRAM through `falcon_probe_nvconfig()`, installs the GPIO-backed I2C adapter, and runs the board-specific initializer selected by `falcon_probe_board()` in `falcon_boards.c`.

Initialization then goes through `falcon_init_nic()`. It selects on-chip SRAM, clears SRAM with `falcon_reset_sram()`, applies workarounds, configures RX FIFO thresholds and hash insertion with `falcon_init_rx_cfg()`, programs B0 RSS and flush event routing when available, and calls `ef4_farch_init_common()` for descriptor caches, interrupt DMA address, fatal interrupt masks, and TX arbitration.

Port setup runs through `falcon_probe_port()` and `falcon_reconfigure_port()`. Reconfiguration polls PHY or internal loopback link state, stops MAC statistics, isolates or drains the MAC wrapper, resets MAC blocks, lets the PHY reconfigure, reprograms XGXS/XMAC state, restarts stats, and publishes link state to the network stack.

Monitoring runs in `falcon_monitor()` under the MAC lock. It checks board health through the selected board monitor, can force low-power PHY mode on sensor failure, polls link changes, re-runs MAC reset/reconfiguration on link transitions, and polls for delayed XMAC alignment recovery.

Reset handling maps driver reset causes in `falcon_map_reset_reason()` and ethtool reset flags in `falcon_map_reset_flags()`. `falcon_reset_hw()` serializes hardware reset against SPI access, while `__falcon_reset_hw()` performs the actual GLB_CTL reset and PCI state save/restore for world resets.

Statistics use a timer-driven XMAC DMA cycle. `falcon_start_nic_stats()` decrements `stats_disable_count` and requests DMA; `falcon_stats_timer_func()` completes the previous DMA and schedules the next one; `falcon_stop_nic_stats()` disables future requests, waits briefly for any in-flight DMA, and completes it. `falcon_update_nic_stats()` merges DMA counters, the no-descriptor drop register, derived bad byte counts, and software stats.

## Dependencies

This file depends on Linux PCI, module, I2C, MII/MDIO, MTD when enabled, timers, locks, and DMA buffer APIs. Driver-local dependencies include register/bitfield accessors from `bitfield.h`, `farch_regs.h`, and `io.h`; generic NIC and port helpers from `efx.h` and `nic.h`; PHY operations from `phy.h` and `mdio_10g.h`; workarounds from `workarounds.h`; and self-test structures from `selftest.h`. It calls board helpers from `falcon_boards.c` and many queue/event/filter helpers from `farch.c`.

## Integration Points

- `struct ef4_nic_type` entries are consumed by the generic driver core for probe, init, reset, interrupt, DMA queue, event queue, stats, filter, MTD, WoL, and port callbacks.
- Board-specific power, sensor, and LED behavior is delegated through `falcon_board(efx)->type`.
- PHY drivers are selected from NVRAM `phy_type` and exposed through `efx->phy_op`.
- SPI and optional MTD operations serialize through `nic_data->spi_lock`, so NVRAM tests, MTD access, and reset are mutually protected.
- The A1 legacy interrupt path is implemented locally as `falcon_legacy_interrupt_a1()`, while B0 uses the generic Falcon-architecture legacy path in `farch.c`.
- B0 RSS setup writes the Toeplitz key and delegates indirection table programming to `ef4_farch_rx_push_indir_table()`.

## Risks

- MAC statistics must be disabled around XMAC/XAUI/MAC resets and some PHY modes. Missing `falcon_stop_nic_stats()`/`falcon_start_nic_stats()` pairing can produce timeouts or corrupt stat reads.
- Reset is tightly coupled to PCI state, the secondary function on A1, and SPI serialization. Changes here can break recovery or concurrent flash/EEPROM access.
- Several paths encode silicon workarounds and revision differences. Register fields differ between A1 and B0, so moving code across revision guards is risky.
- SPI access is chunked to an oword-sized command window and can be interrupted. Higher-level callers must handle partial `retlen` and `-EINTR`.
- Board health failures in `falcon_monitor()` can place the PHY into low power and reconfigure the port; false-positive sensor handling can take the link down.
- NVRAM parsing assumes compatible structure versions and checksum behavior; changes can make boards unprobeable.

## Test and Build Signals

- Compile coverage should include both Falcon A1 and B0 `ef4_nic_type` tables and optional `CONFIG_SFC_FALCON_MTD` paths.
- Hardware or emulation tests should exercise NIC probe, NVRAM checksum validation, board initialization through I2C, port reconfiguration, link transitions, reset recovery, and statistics start/stop cycles.
- Self-test signals include `falcon_test_nvram()` and B0 `falcon_b0_test_chip()`, which performs register bit-sweep tests using `ef4_farch_test_registers()`.
- Interrupt tests route through `ef4_farch_irq_test_generate()` for both revisions, with A1 using `falcon_legacy_interrupt_a1()` for legacy interrupts.
- Useful runtime signals are netif logs for SPI timeouts, XMAC/XAUI reset timeouts, MAC reset failure, SRAM reset timeout, invalid NVRAM, sensor fault shutdown, and statistics DMA timeout.
