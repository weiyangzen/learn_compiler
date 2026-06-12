# Research: sources/linux/drivers/iio/adc/ti-ads7950.c

## Purpose

This SPI IIO driver supports the TI ADS7950/ADS7951/ADS7952/ADS7953 and ADS7954-ADS7961 families, covering 4/8/12/16 channel variants at 12/10/8 bit resolution. It provides direct and triggered-buffer voltage sampling plus a four-line GPIO controller implemented through the ADC's GPIO command mode.

## Important APIs/Data Structures

- `struct ti_ads7950_state` stores SPI transfer/message templates for ring and direct reads, a mutex, GPIO chip, VREF regulator or ACPI default, command-setting bitmasks, and DMA-aligned TX/RX buffers.
- `struct ti_ads7950_chip_info` selects the per-variant IIO channel table.
- Channel declaration macros generate static channel tables with variant-specific realbits and scan shifts.
- `ti_ads7950_info` exposes raw reads and `update_scan_mode`.
- GPIO callbacks implement direction, get, and set by updating ADC command bitmasks over SPI.

## Control Flow

Probe configures SPI for 16-bit words and chip-select-per-word behavior, allocates and initializes the IIO device, builds a ring SPI message for buffered scans, and builds a three-transfer direct-read message. It gets the VREF regulator, enables it, sets up a triggered buffer, initializes manual and GPIO command settings, registers the IIO device, then registers a GPIO chip. Direct reads send a manual channel command through the three-frame sequence because returned data lags channel selection; the code verifies that the returned channel tag matches the requested channel before extracting the sample. Buffered scan-mode setup writes a command per active channel and appends two dummy words, then the trigger handler transfers the ring and pushes `rx_buf[2]` onward to compensate for pipeline latency.

## Dependencies

The driver depends on SPI, IIO triggered buffers, GPIO controller APIs, regulators, ACPI detection, mutexes, and module device tables.

## Integration Points

It binds to many `ti,ads79xx` OF/SPI IDs. Userspace sees IIO voltage channels and, separately, a GPIO chip with four sleepable GPIOs. ACPI systems use a hard-coded 5000 mV reference default while other systems require a `vref` regulator.

## Risks

The ADC has multi-frame conversion latency; errors in dummy-word count or buffer offset will shift channel data. GPIO and ADC sampling share command bitmasks and SPI buffers, making `slock` essential. Probe uses manual cleanup paths rather than all-devm registration because IIO and GPIO registrations have ordering constraints. Range calculation doubles VREF when the 5 V range bit is set, so command bitmask corruption affects scale.

## Test/Build Signals

Build signals require SPI, IIO triggered buffer, GPIO, regulator, and ACPI support. Runtime signals include correct channel-tag verification for raw reads, buffered scans aligned with active scan masks, scale matching VREF/range mode, GPIO direction/get/set behavior, and clean teardown unregistering GPIO, IIO, buffer, regulator, and mutex resources.

