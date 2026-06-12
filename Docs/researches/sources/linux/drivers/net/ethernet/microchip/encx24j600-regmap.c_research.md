# Research: sources/linux/drivers/net/ethernet/microchip/encx24j600-regmap.c

## Purpose

This file implements regmap bus helpers for the Microchip ENCX24J600 Ethernet family. It translates Linux regmap read/write/update operations into the chip's SPI command formats, handles bank switching for special-function registers, exposes raw SPI command helpers, and provides a second regmap for PHY register access through the chip's MII management registers.

## Important APIs/Data Structures

- `struct encx24j600_context` comes from `encx24j600_hw.h` and is expected to contain at least the SPI device, current bank, mutex, main `regmap`, and PHY `phymap`.
- `encx24j600_switch_bank()` sends a bank-select SPI command and updates `ctx->bank`.
- `encx24j600_cmdn()` sends a one-byte opcode followed by an arbitrary data payload using a two-transfer SPI message.
- `regmap_lock_mutex()` and `regmap_unlock_mutex()` provide regmap locking through `ctx->mutex`.
- `regmap_encx24j600_sfr_read()` and `regmap_encx24j600_sfr_update()` implement banked and unbanked special-function-register accesses, including optimized three-byte pointer commands for selected high registers.
- `regmap_encx24j600_reg_update_bits()` maps regmap bit updates into chip bit-field set/clear commands for allowed low register ranges.
- Exported helpers `regmap_encx24j600_spi_write()` and `regmap_encx24j600_spi_read()` expose raw SPI command access to the main driver.
- `regcfg` configures the primary register regmap: 8-bit registers, 16-bit values, max register `0xee`, stride 2, little-endian values, maple cache, readable/writeable/volatile/precious filters, and custom lock callbacks.
- `phycfg` configures the PHY regmap: 8-bit registers, 16-bit values, max register `0x1f`, little-endian values, maple cache, and PHY-specific readable/writeable/volatile filters.
- `devm_regmap_init_encx24j600()` initializes both managed regmaps and exports that setup function.

## Control Flow

Main regmap writes enter `regmap_encx24j600_write()`. Commands above `0xa0` are treated as raw SPI commands and delegated to `regmap_encx24j600_spi_write()`. Other writes are limited to one or two data bytes and sent through SFR update logic. Reads enter `regmap_encx24j600_read()`, validate a one-byte register address, dispatch high command registers through raw SPI read, limit SFR values to two bytes, and call SFR read logic.

SFR reads and writes choose among three access styles. Low addresses below `0x80` use banked command opcodes and perform bank switching when the target is in the banked subset. Selected pointer registers above `0x80` are translated to dedicated short SPI commands. Unsupported data windows such as `EGPDATA`, `ERXDATA`, and `EUDADATA` return `-EINVAL` through this regmap path.

PHY regmap reads write `MIREGADR`, start a read by writing `MICMD`, sleep for the required access latency, poll `MISTAT` until `BUSY` clears, clear `MICMD`, and read `MIRD`. PHY writes program `MIREGADR`, write `MIWR`, then poll `MISTAT` until completion.

Initialization in `devm_regmap_init_encx24j600()` initializes the context mutex, assigns it as the main regmap lock argument, creates the main register regmap, then creates the PHY regmap. Any regmap creation error is returned to the caller.

## Dependencies

The file depends on Linux SPI, regmap, mutex, delay, module, errno, and netdevice headers. It includes `encx24j600_hw.h` for register IDs, command opcodes, bank masks, PHY register constants, and context definition. It is built with the main ENCX24J600 driver by the Microchip Makefile when `CONFIG_ENCX24J600` is enabled.

## Integration Points

- The main ENCX24J600 driver calls `devm_regmap_init_encx24j600()` to obtain `ctx->regmap` and `ctx->phymap`.
- Main-driver direct SPI paths can use exported `regmap_encx24j600_spi_write()` and `regmap_encx24j600_spi_read()`.
- The primary regmap integrates with Linux regmap caching, access validation, locking, and update-bits APIs.
- The PHY regmap provides an abstract register interface over the chip's indirect MII management registers.
- Module metadata identifies the file as "Microchip ENCX24J600 helpers".

## Risks

- The main `regcfg` object is static and `regcfg.lock_arg` is assigned at initialization time; multiple devices would share the same config object, so concurrent initialization assumptions deserve attention.
- Bank tracking relies on `ctx->bank` matching hardware state; raw SPI bank-select commands outside this helper could desynchronize the cache.
- Unsupported memory data windows return `-EINVAL`, so callers must use the intended raw buffer command path instead of normal regmap accesses for packet memory.
- PHY polling loops call `cpu_relax()` until `BUSY` clears with no explicit timeout in this file, so hardware faults could spin longer than desired.
- Readable/writeable/volatile/precious register filters must stay synchronized with the hardware header and main driver expectations.

## Test/Build Signals

- Build success requires the exported symbols to match declarations used by the main ENCX24J600 driver and `encx24j600_hw.h`.
- Probe-time validation should show successful creation of both regmaps from `devm_regmap_init_encx24j600()`.
- Runtime validation should cover banked SFR reads/writes, update-bits set/clear commands, raw SPI command reads/writes, PHY register reads/writes, cache behavior for volatile registers, and error returns for unsupported data-window accesses.
