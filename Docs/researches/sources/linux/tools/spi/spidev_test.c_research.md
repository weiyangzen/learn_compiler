# Research: sources/linux/tools/spi/spidev_test.c

## Purpose

`spidev_test.c` is a configurable userspace SPI exerciser for the spidev UAPI. It can set mode flags, speed, delay, word size, transfer literal/file/default/random data, dump traffic, and measure looped transfer throughput.

## Important APIs/Data Structures

Global options hold device path, mode bits, bits per word, speed, delays, input/output files, transfer size, iteration count, and verbosity. `struct spi_ioc_transfer` in `transfer()` carries the active transfer to `SPI_IOC_MESSAGE(1)`. `hex_dump()` formats buffers. `unescape()` converts `\xNN` command-line byte escapes. `transfer_escaped_string()`, `transfer_file()`, and `transfer_buf()` prepare different transfer sources. `parse_opts()` maps short and long options to spidev mode and transfer settings.

## Control Flow

`main()` parses options, rejects simultaneous literal and file input, opens the device, writes and reads back SPI mode, bits per word, and max speed, then performs one of four transfer modes: literal string, input file, repeated random buffers, or the built-in default command. Loopback mode compares transmitted and received random buffers and exits on mismatch.

## Dependencies

The program depends on libc, `getopt_long()`, Linux ioctl definitions, and `<linux/spi/spidev.h>`. It requires a spidev device node and controller support for requested mode bits such as dual, quad, octal, 3-wire, or loopback.

## Integration Points

It is built and installed by `tools/spi/Makefile`. It directly validates the kernel spidev ABI and SPI controller driver behavior by issuing standard ioctls.

## Risks

Requested mode bits may be silently masked by drivers; the code warns when readback differs. Random transfer mode allocates per iteration and uses `random()` without explicit seeding. Output-file writes overwrite the target path. Some combinations of TX/RX multi-bit flags deliberately null one buffer unless loopback is set, which can surprise protocol tests.

## Test/Build Signals

Successful execution prints mode, bits per word, and speed. Verbose mode dumps TX/RX buffers. Loopback mode provides a strong self-check by comparing buffers. Throughput mode prints periodic rates and final totals.
