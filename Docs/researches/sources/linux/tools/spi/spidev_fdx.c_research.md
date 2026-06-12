# Research: sources/linux/tools/spi/spidev_fdx.c

## Purpose

`spidev_fdx.c` is a compact SPI full-duplex test utility for `/dev/spidevB.D`. It can issue a two-transfer SPI message and/or a simple read, then print returned bytes and current device settings.

## Important APIs/Data Structures

`do_msg()` builds a two-element `struct spi_ioc_transfer` array: one transmit byte followed by a receive transfer. `do_read()` performs a plain character-device `read()` with length clamped to 2..32 bytes. `dumpstat()` reads mode, bit order, bits per word, and max speed through SPI ioctls. CLI options are `-m N`, `-r N`, `-v`, and `-h` plus the spidev path.

## Control Flow

`main()` parses options, opens the device read/write, prints device status, optionally sends an SPI message, optionally performs a read, closes the file descriptor, and exits. Errors in individual operations are printed and return to the caller rather than aborting the whole program.

## Dependencies

The file depends on libc system calls and `<linux/spi/spidev.h>` ioctl definitions. It requires a loaded spidev device node and permissions to open it.

## Integration Points

It is built by `tools/spi/Makefile` and exercises the kernel spidev UAPI. It is useful for quick controller/device smoke tests where a known command byte and response length are enough.

## Risks

Buffers are fixed at 32 bytes, so larger requested lengths are silently clamped. The transmitted command is hard-coded to `0xaa`. The `verbose` flag is parsed but unused. Plain `read()` behavior depends on the SPI device protocol and may not be meaningful for all devices.

## Test/Build Signals

Build success comes through the SPI Makefile. Runtime success prints status plus `response(...)` and/or `read(...)` bytes. Ioctl/read/open failures produce `perror()` messages.
