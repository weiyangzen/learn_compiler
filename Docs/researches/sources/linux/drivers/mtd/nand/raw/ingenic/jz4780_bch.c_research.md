# Research: sources/linux/drivers/mtd/nand/raw/ingenic/jz4780_bch.c

## Purpose
This file implements the Ingenic JZ4780 BCH hardware ECC engine. It registers a platform driver for `ingenic,jz4780-bch`, initializes common ECC state, sets the BCH clock rate, and supplies BCH calculate/correct callbacks.

## Important APIs/Data Structures
The register definitions cover BCH control, count, data, parity, error-location, and interrupt/status registers. `jz4780_bch_ops` is the `ingenic_ecc_ops` table consumed by the common ECC layer. The file uses `BCH_CLK_RATE` to request a 200 MHz BCH clock after common probe succeeds.

Important helpers are `jz4780_bch_reset()`, `jz4780_bch_disable()`, `jz4780_bch_write_data()`, `jz4780_bch_read_parity()`, and `jz4780_bch_wait_complete()`.

## Control Flow
Probe calls `ingenic_ecc_probe()`, retrieves the initialized `struct ingenic_ecc`, and sets the clock rate. Calculation locks the ECC mutex, resets for encode with block size, parity size, and strength fields, writes the data buffer, waits for `BCH_BHINT_ENCF`, reads parity bytes, disables the engine, and unlocks. Correction resets for decode, writes data followed by stored parity, waits for `BCH_BHINT_DECF`, returns `-EBADMSG` on uncorrectable status, and otherwise reads hardware error entries to XOR masks into two-byte data locations.

## Dependencies
The driver depends on the common Ingenic ECC framework, clock APIs, iopoll helpers, memory-mapped I/O, and platform OF matching. It shares the `struct ingenic_ecc_params` contract with the NAND controller.

## Integration Points
The main Ingenic NAND controller obtains this ECC engine through a device-tree phandle and calls it through `ingenic_ecc_calculate()` and `ingenic_ecc_correct()`. The JZ4780 NAND SoC info uses the wider command/address offsets that correspond to this newer platform.

## Risks
`jz4780_bch_reset()` does not validate whether `params->size`, `params->bytes`, and `params->strength` fit the declared register masks; invalid values can be truncated by hardware fields. `clk_set_rate()` return value is ignored. Error correction trusts the hardware-reported index and mask and writes two bytes at `(index * 2)`, so invalid error locations could corrupt memory if hardware or parameters are wrong. Timeout is fixed at 100 ms.

## Test/Build Signals
Build the `jz4780-bch` module or built-in driver with the common Ingenic ECC code. Runtime signals include successful clock rate setup, encode/decode completion polling, parity generation for the NAND controller's ECC geometry, correctable bitflip accounting, and uncorrectable error returns.
