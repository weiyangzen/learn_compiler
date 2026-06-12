# Research: sources/linux/drivers/iio/adc/ti-ads1018.c

## Purpose
This file implements an SPI IIO driver for TI ADS1018 and ADS1118 ADCs with voltage channels and an internal temperature channel. It supports direct one-shot reads, configurable PGA scale and data rate, one-hot buffered capture, and an optional device-owned data-ready trigger using a DRDY GPIO or SPI IRQ.

## Important APIs/Data Structures
- `struct ads1018_chip_info` describes chip name, channels, data-rate table, PGA gain table, and temperature scale.
- `struct ads1018` stores SPI device, optional IIO trigger, DRDY GPIO/IRQ, per-channel PGA/data-rate modes, chip info, reusable SPI message, and aligned TX/RX buffers.
- `ads1018_single_shot()` writes a one-shot configuration, waits a data-rate-derived delay, then reads the conversion.
- `ads1018_read_raw()` and `ads1018_write_raw()` provide direct raw/scale/sample-frequency operations under `iio_device_claim_direct()`.
- `ads1018_set_trigger_state()` locks the SPI bus and holds chip select so the shared DRDY/MISO behavior can generate interrupts.

## Control Flow
Probe allocates state, initializes default PGA/data-rate modes, prepares a reusable SPI read message, sets up optional DRDY trigger resources, installs a triggered buffer with one-hot scan validation, and registers IIO.

Direct reads perform one-shot conversions at the maximum data-rate mode for raw data, or return current per-channel scale/sample-frequency settings. Buffer preenable configures continuous conversion for the selected active channel and writes it to the device; the trigger handler reads conversion data either with exclusive SPI bus handling for the owned trigger or plain SPI reads for external triggers.

## Dependencies
- Uses SPI, GPIO descriptors, IRQs, IIO trigger registration, IIO triggered buffers, bitfield helpers, and one-hot scan-mask validation.

## Integration Points
- OF/SPI IDs choose ADS1018 12-bit or ADS1118 16-bit channel tables and scale tables.
- Optional `drdy` GPIO or `spi->irq` creates a private trigger named from the IIO device and GPIO connection id.
- The driver can also operate with external IIO triggers; in that case it polls/reads SPI without the private DRDY lock path.

## Risks
- The private trigger deliberately locks the SPI bus and holds CS low while enabled; any other consumer sharing the bus could be blocked for the buffer lifetime.
- DRDY IRQ polarity/value handling assumes the GPIO active-level setup matches the hardware signal.
- Direct one-shot reads always use the highest data-rate mode, not the per-channel configured data-rate mode used for buffering.
- `ads1018_write_raw_get_fmt()` returns micro format for sample frequency, although sample frequency values are plain integers.

## Test/Build Signals
- Test direct raw/scale/sample-frequency reads and writes, ADS1018 and ADS1118 scale differences, temperature channel reads, buffer operation with private DRDY trigger and external trigger, one-hot validation, and operation without any IRQ.
