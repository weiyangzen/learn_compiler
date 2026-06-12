# Research: sources/linux/drivers/input/touchscreen/goodix_berlin_spi.c

## Purpose
`goodix_berlin_spi.c` is the SPI transport wrapper for Goodix Berlin ICs. It implements custom regmap bus callbacks for the Berlin SPI framing and delegates the rest to the shared Berlin core.

## Important APIs/Data Structures
The main APIs are `goodix_berlin_spi_read()`, `goodix_berlin_spi_write()`, and `goodix_berlin_spi_probe()`. SPI reads use flag `0xF1`, a 4-byte big-endian address, revision-specific dummy bytes, then returned data. Writes use flag `0xF0`, a 4-byte address, then payload. IC descriptors define GT9897 revision A and GT9916 revision D addresses and read prefix sizes.

## Control Flow
Probe forces SPI mode 0 and 8 bits per word, runs `spi_setup()`, computes max raw regmap read/write sizes after transport prefix overhead, initializes a custom regmap with read/write callbacks, and calls `goodix_berlin_probe()`. The common core then performs power-on, version/IC-info validation, input registration, and IRQ handling.

## Dependencies
The file depends on SPI, regmap custom bus callbacks, unaligned big-endian address helpers, input IDs, and `goodix_berlin.h`.

## Integration Points
It registers a `spi_driver` named `goodix-berlin-spi`, supplies shared PM ops and sysfs groups from the core, and matches GT9897/GT9916 via SPI IDs and OF compatible strings.

## Risks
Framing errors in prefix length, dummy byte count, or address endian conversion would corrupt all register accesses. The code subtracts prefix length from `spi_max_transfer_size()`, so small controller limits could constrain regmap raw operations. The callbacks allocate temporary buffers per transfer; allocation failures propagate as I/O failures.

## Test/Build Signals
`module_spi_driver()` and SPI/OF device tables are the build/autoload signals. Runtime diagnostics include SPI transfer errors and any common-core probe failures after regmap setup.
