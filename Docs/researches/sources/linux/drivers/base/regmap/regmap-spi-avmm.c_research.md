# Research: sources/linux/drivers/base/regmap/regmap-spi-avmm.c

## Purpose

This file implements regmap access over Intel’s SPI Slave to Avalon Master Bridge protocol. It is a protocol-heavy transport that converts simple regmap reads and writes into transaction-layer, packet-layer, and physical-layer byte streams understood by a bridge IP inside the SPI slave.

## Important APIs and Data Structures

- Protocol headers:
  - `struct trans_req_header`
  - `struct trans_resp_header`
- Runtime context: `struct spi_avmm_bridge`
- Core helpers:
  - `br_trans_tx_prepare()`
  - `br_pkt_phy_tx_prepare()`
  - `br_do_tx()`
  - `br_do_rx_and_pkt_phy_parse()`
  - `br_rd_trans_rx_parse()`
  - `br_wr_trans_rx_parse()`
  - `do_reg_access()`
  - `spi_avmm_bridge_ctx_gen()`
- Regmap callbacks:
  - `regmap_spi_avmm_gather_write()`
  - `regmap_spi_avmm_write()`
  - `regmap_spi_avmm_read()`
- Public initializers:
  - `__regmap_init_spi_avmm()`
  - `__devm_regmap_init_spi_avmm()`

## Control Flow

Every read or write funnels into `do_reg_access()`. That function clears bridge buffer state, formats a transaction-layer request with `br_trans_tx_prepare()`, escapes and packetizes it into a physical-layer stream with `br_pkt_phy_tx_prepare()`, transmits the request over SPI with `br_do_tx()`, receives and parses the response with `br_do_rx_and_pkt_phy_parse()`, and then decodes the final transaction-layer response according to whether the operation was a read or write.

Transaction preparation chooses one of four transaction codes: single read, sequential read, single write, or sequential write. It always uses 32-bit register addresses and 32-bit values. Write payloads are stored little-endian in the transaction buffer.

Packet/physical preparation inserts SOP, EOP, channel, and escape markers while escaping any byte that collides with reserved packet or physical-layer symbols. When the SPI word size is larger than one byte, the function pads with idle symbols in a way that avoids allowing the slave to emit a response while the master is still ignoring MISO during the transmit phase.

Receive parsing reads one SPI word at a time because the number of returned idle bytes is unpredictable. The parser ignores leading idle bytes until SOP, handles escape and channel markers, stops once it sees the last normal byte after EOP, and times out if only invalid words arrive for too long.

Bridge creation configures the SPI device for mode 1 and prefers 32 bits per word, falling back to 8 bits if setup fails. In 32-bit mode it installs a word-swap callback because the protocol wants little-endian byte order inside an MSB-first SPI word.

## Dependencies

- Linux SPI core, including `spi_setup()`, `spi_write()`, and `spi_read()`.
- Regmap core for formatted requests and lifecycle ownership.
- Endian conversion helpers and kernel time/jiffies APIs.

## Integration Points

- Intended for FPGA or SoC peripherals that expose registers behind the Intel SPI-to-Avalon bridge IP.
- Exposes raw regmap limits of one 32-bit write value or up to 256 32-bit read values per transfer, reflecting protocol buffer sizing.
- Supplies a custom `free_context` so the regmap core can release the bridge context.

## Risks

- This is the most protocol-fragile backend in the set: mistakes in escaping, framing, timeout handling, or byte swapping will break communication despite valid SPI traffic.
- Only 32-bit register addresses and 32-bit values are supported.
- The receive loop relies on timing heuristics and an extra read after timeout to distinguish scheduler delay from hardware stall; that is pragmatic but subtle.
- The bridge mutates SPI mode and bits-per-word during setup, so drivers sharing assumptions about the SPI device configuration need to coordinate.

## Test and Build Signals

- No file-local tests are present despite the protocol complexity.
- The extensive inline protocol commentary is a maintenance signal that the implementation is specification-driven.
- Real hardware or high-fidelity emulation is likely required for meaningful validation of the framing and timeout paths.
