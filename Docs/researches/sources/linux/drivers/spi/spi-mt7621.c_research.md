# Research: sources/linux/drivers/spi/spi-mt7621.c

## Purpose

This file provides a SPI host driver for the MediaTek/Ralink MT7621 controller. The hardware is treated as a half-duplex, SPI-flash-oriented controller with native support for two chip selects and a "more buffer" mode for batching command/write bytes before reads.

## Important APIs/Data Structures

`struct mt7621_spi` stores the SPI controller pointer, MMIO base, system clock rate, currently programmed SPI speed, and `pending_write` byte count used to combine write and read phases. Register helpers `mt7621_spi_read()` and `mt7621_spi_write()` wrap MMIO access.

The main SPI hooks are `mt7621_spi_setup()`, `mt7621_spi_prepare_message()`, `mt7621_spi_set_native_cs()`, and `mt7621_spi_transfer_one()`. Transfer helpers include `mt7621_spi_prepare()` for baud/mode programming, `mt7621_spi_wait_till_ready()` for busy polling, `mt7621_spi_write_half_duplex()`, `mt7621_spi_read_half_duplex()`, and `mt7621_spi_flush()`.

## Control Flow

Probe matches `ralink,mt7621-spi`, maps controller registers, gets and enables the system clock, allocates a SPI host, initializes half-duplex host capabilities, sets two native chip selects, resets the device, and registers the controller.

Before a message, the driver waits for controller idle, scans message transfers for the lowest requested speed, and programs the divider. Although the SPI API exposes CPOL/CPHA fields, `mt7621_spi_prepare()` intentionally clears CPHA and CPOL because the silicon is documented in comments as reliable only in mode 0. LSB-first mode is propagated.

CS assertion selects "device 7" in the master register, enables more-buffer mode, disables broken full-duplex behavior, resets `pending_write`, and writes the active CS polarity bit. `transfer_one` rejects simultaneous TX/RX buffers with `-EIO`; pure TX transfers pack bytes into opcode/data registers with special byte-order handling for the opcode word, while pure RX transfers first flush any pending write bytes and then issues read chunks up to 32 bytes via `MT7621_SPI_MOREBUF`.

## Dependencies

The file depends on platform device probing, device tree matching, reset control through `device_reset()`, the common clock framework, SPI core host registration, MMIO accessors, delay helpers, and GPIO descriptor support delegated to the SPI core.

## Integration Points

It registers as platform driver `spi-mt7621` with compatible `ralink,mt7621-spi`. SPI children attach through the standard SPI core; only two native chip-select lines are advertised, and GPIO descriptors are enabled for board setups needing them. The driver is intentionally constrained to half-duplex transfers.

## Risks

The driver forces SPI mode 0 despite accepting only `SPI_LSB_FIRST` in `mode_bits`, so devices requiring CPOL/CPHA modes are not supported. The `pending_write` mechanism and MT7621 opcode byte swizzle are fragile integration points for command-plus-read sequences. Busy waiting uses a fixed 2000 microsecond loop and may return timeouts under slow hardware conditions. Full-duplex transfers are rejected because the controller shifts extra data, so generic SPI clients expecting full duplex will fail.

## Test/Build Signals

Useful build signals are successful compilation with `CONFIG_SPI` and OF platform support. Runtime signals include probe logging `sys_freq`, successful `device_reset()`, `spi_register_controller()` success, stable reads through half-duplex flash transactions, no `-ETIMEDOUT` from `mt7621_spi_wait_till_ready()`, and expected rejection of full-duplex transfers.
