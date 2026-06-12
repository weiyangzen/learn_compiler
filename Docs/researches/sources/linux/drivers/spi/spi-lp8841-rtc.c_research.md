# Research: sources/linux/drivers/spi/spi-lp8841-rtc.c

## Purpose
`spi-lp8841-rtc.c` provides a bit-banged SPI host for the ICP DAS LP-8841 RTC wiring, intended to drive a Maxim DS1302-style RTC through memory-mapped GPIO/control bits.

## Important APIs/data structures
- `struct spi_lp8841_rtc` stores the mapped I/O address and current output state bits.
- Inline helpers `setsck`, `setmosi`, and `getmiso` manipulate CLK, MOSI, and MISO bits.
- `bitbang_txrx_be_cpha0_lsb()` implements LSB-first CPHA0 bit transfer with microsecond sleeps.
- SPI callbacks are `spi_lp8841_rtc_setup`, `spi_lp8841_rtc_set_cs`, and `spi_lp8841_rtc_transfer_one`.

## Control flow
Probe allocates a host, marks it half-duplex, configures one chip select, active-high/3-wire/LSB-first mode support, 8-bit words, maps resource 0, and registers the controller. Setup rejects active-low CS, MSB-first, or non-3-wire devices. `set_cs` resets state, optionally asserts CE with delays. Transfers are either write-only or read-only: writes clear `nWE` and clock out each byte; reads set `nWE`, clock in bytes, and store RX data. Each transfer finalizes immediately.

## Dependencies
The driver depends on platform devices, MMIO byte access, SPI core, and OF matching. Source-visible module wiring uses `module_platform_driver(spi_lp8841_rtc_driver)`, `MODULE_DEVICE_TABLE(of, spi_lp8841_rtc_dt_ids)`, and `MODULE_ALIAS("platform:" DRIVER_NAME)`.

## Integration points
The OF compatible is `icpdas,lp8841-spi-rtc`, and the module alias is `platform:spi_lp8841_rtc`. It exposes a single SPI host for an RTC protocol driver that requires active-high, 3-wire, LSB-first operation.

## Risks
The transfer path is strictly half-duplex and rejects transfers with neither TX nor RX but does not support simultaneous TX/RX. Timing uses `usleep_range(1, 2)` style delays, so throughput is low and scheduler-sensitive. The local bitbang helper is specialized for CPHA0/LSB-first and not a generic SPI engine.

## Test/build signals
Source-level build signals include the platform-driver declaration, OF table export, platform alias, and module metadata. Runtime validation should check successful MMIO mapping, controller registration, setup rejection of unsupported modes, and RTC read/write behavior on LP-8841 hardware.
