# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_spi.c

## Purpose

This file implements the SPI transport, static configuration upload, reset commands, register maps, and per-chip capability descriptors for SJA1105/SJA1110 switches. It is the low-level hardware access layer used by dynamic config, PTP, MDIO, ethtool, and the main DSA driver.

## Important APIs/Data Structures

- `struct sja1105_chunk` tracks one chunked SPI payload segment, buffer pointer, length, and register address.
- `sja1105_xfer_buf()`, `sja1105_xfer_u64()`, and `sja1105_xfer_u32()` are the public SPI transfer helpers.
- `sja1105_spi_message_pack()` packs the 4-byte SPI command header.
- Reset helpers `sja1105et_reset_cmd()`, `sja1105pqrs_reset_cmd()`, and `sja1110_reset_cmd()` implement family-specific reset behavior.
- `struct sja1105_status` and `sja1105_status_get()` validate static configuration upload.
- `sja1105et_regs`, `sja1105pqrs_regs`, and `sja1110_regs` define chip-family register address maps.
- Exported `struct sja1105_info` descriptors describe every supported chip variant, including IDs, table ops, dynamic ops, tag protocol, PTP behavior, register map, port features, MDIO callbacks, FDB callbacks, and reset callbacks.

## Control Flow

- SPI transfers are split into chunks that respect `priv->max_xfer_len`; each chunk sends a header transfer plus a data transfer through `spi_sync_transfer()`.
- For PTP-aware reads/writes, the transfer chosen for software timestamp capture depends on whether the operation is a read of PHC state or a write that changes PHC state.
- Static config upload validates and packs the in-memory static config, recalculates the final CRC, inhibits TX on all ports, resets the switch, writes the packed config, and polls status bits for device-ID, local CRC, global CRC, and configuration validity errors with retry handling.
- Chip descriptor selection happens elsewhere during probe, but the descriptors in this file provide all downstream feature decisions.

## Dependencies

- Includes Linux SPI and packing headers plus `sja1105.h`.
- Uses static configuration helpers for validation, packing, length calculation, table-header packing, and CRC.
- Uses PTP command packers and timestamp callbacks declared in `sja1105_ptp.h` through the main driver header.
- References feature helpers implemented in other SJA1105 files, such as FDB add/delete, clocking setup, RGMII delay setup, SJA1110 microcontroller disable, and PCS MDIO access.

## Integration Points

- `sja1105_main.c` uses chip descriptors for probe-time ID correction, DSA port count, setup capabilities, switch ops behavior, and feature gating.
- Dynamic config, ethtool, PTP, MDIO, and static reload paths all use the SPI transfer helpers exported here.
- Static config upload is called by initial setup and every full static reload in `sja1105_main.c`.
- The register maps feed stats, PTP, MDIO, clocking, reset, config, status, and port-control access across the driver.

## Risks

- SPI controller limits are handled by chunking, but register address increments assume word-addressed 32-bit registers and lengths compatible with the hardware protocol.
- Static config upload resets the switch and inhibits TX; failures after TX inhibit but before successful upload must be handled by higher-level setup/reload paths.
- Chip descriptors are dense and easy to misconfigure: wrong register map, dynamic ops, PTP bit width, supported interfaces, or internal PHY map changes behavior across many subsystems.
- SJA1110 uses switch-core reset instead of full cold reset to avoid microcontroller interference, so changing reset semantics can affect board boot behavior.

## Test/Build Signals

- Build signal: every `struct sja1105_info` callback and table ops reference must resolve for all supported chip variants.
- Probe signal: `sja1105_check_device_id()` should read IDs through these transfer helpers and match one of the descriptors.
- Static upload signal: successful setup requires no status bits for ID mismatch, local CRC failure, global CRC failure, or invalid configuration after retries.
- Runtime signal: ethtool stats, PTP clock operations, MDIO/PCS access, dynamic config, and static reloads all indirectly validate the SPI transfer helpers and register maps.
