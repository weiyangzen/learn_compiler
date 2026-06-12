# Research: sources/linux/drivers/iio/adc/ti-ads1298.c

## Purpose

This SPI IIO driver supports the TI ADS1298 ECG/biopotential ADC family. It discovers the exact ADS129x/ADS129xR variant from the ID register, exposes voltage channels through direct reads and a software IIO buffer, and manages the chip's command/register protocol, sampling rate, PGA scale, reference selection, reset, regulators, clock, and DRDY interrupt.

## Important APIs/Data Structures

- `struct ads1298_private` holds the SPI device, optional clock, AVDD/VREF regulators, regmap, completion, DRDY/SPI busy handshake state, and DMA-aligned command/RDATA buffers.
- `ads1298_channels` defines up to eight signed 24-bit voltage channels with raw, scale, sampling-frequency, and oversampling-ratio attributes.
- `ads1298_regmap_config` maps custom SPI `RREG`/`WREG` register access into regmap, with LOFF status registers marked volatile.
- `ads1298_info` wires IIO callbacks for `read_raw`, `write_raw`, `update_scan_mode`, and debugfs register access.
- `ads1298_setup_ops` starts and stops conversions when the IIO buffer is enabled or disabled.

## Control Flow

Probe allocates the IIO device, gets optional reset GPIO and VREF regulator, enables clock and AVDD, initializes regmap, resets the chip, and calls `ads1298_init()`. Initialization leaves RDATAC mode, reads chip ID to determine name and channel count, enables an internal test signal, and configures either external or internal reference voltage. Direct raw reads claim direct mode, enable the requested channel, enter single-shot mode, send `START`, wait for DRDY completion, and sign-extend the 24-bit sample from the shared RDATA buffer. Buffered operation disables single-shot mode, starts continuous conversion, and uses falling DRDY interrupts to launch asynchronous SPI RDATA transfers; the completion callback demultiplexes active channels and pushes samples to the IIO buffer.

## Dependencies

The driver depends on SPI, regmap, IIO core, IIO kfifo buffers, GPIO descriptors, clocks, regulators, completions, spinlocks, and unaligned big-endian helpers. Device firmware may provide `reset`, `clk`, `avdd`, and optional `vref`.

## Integration Points

It registers as `ads1298` for SPI and OF compatible `ti,ads1298`. Userspace integrates through IIO raw/scale/sampling-frequency attributes, debugfs register access, and buffered capture. The falling-edge SPI IRQ is the device DRDY signal.

## Risks

Direct and buffered modes share the same RX buffer and DRDY completion path, so the direct-mode claim and busy counter are important. The busy counter intentionally tracks DRDY during in-flight SPI and can still lose samples if more than one DRDY arrives before completion. Register access is speed-limited to the ADC clock because command decode timing is sensitive. Channel count comes from hardware ID, so unexpected ID values fail probe.

## Test/Build Signals

Build coverage comes from compiling the SPI driver with IIO, regmap, regulator, GPIO, and clock support. Runtime signals include successful probe with a derived name such as `ads1298`, readable raw samples, correct scale changes when VREF/PGA changes, writable sampling frequency, populated debugfs register access, and buffer captures without DRDY timeouts or overrun warnings.

