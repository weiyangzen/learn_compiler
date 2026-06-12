# Research: sources/linux/drivers/staging/fbtft/fbtft-bus.c

## Purpose
Provides shared fbtft bus helpers for controller register writes and framebuffer memory transfers over 8-bit, 9-bit, and 16-bit buses.

## Important APIs/Data Structures
Macro `define_fbtft_write_reg()` generates exported register writers for 8-bit-over-8, 16-bit-over-8, and 16-bit-over-16 modes. Explicit helpers include `fbtft_write_reg8_bus9()`, `fbtft_write_vmem16_bus8()`, `fbtft_write_vmem16_bus9()`, `fbtft_write_vmem8_bus8()`, and `fbtft_write_vmem16_bus16()`. All operate on `struct fbtft_par`, `par->buf`, `par->txbuf`, GPIO DC state, and `par->fbtftops.write()`.

## Control Flow
Register writers package a command word with DC low, optionally add startbyte handling, then transmit data arguments with DC high. VMEM writers chunk framebuffer data through `par->txbuf` when available, convert endianness or 9-bit DC tagging as needed, and call the low-level write callback until the requested length is sent.

## Dependencies
Depends on fbtft core structures, SPI metadata for 9-bit emulation, GPIO consumer DC control, endian helpers, and exported symbol linkage for panel drivers.

## Integration Points
Panel drivers select these helpers through fbtft core defaults or custom `fbtftops` callbacks. The functions are exported for module use by separately built controller drivers.

## Risks
`fbtft_write_vmem8_bus8()` is intentionally unimplemented and returns `-1`. The varargs register writer assumes callers pass values matching the configured register width. Startbyte and 9-bit emulation paths are sensitive to buffer sizing and alignment.

## Test/Build Signals
No local build was run for this research note. Build signals are the Kconfig/Makefile selection path for `sources/linux/drivers/staging/fbtft/fbtft-bus.c`, successful compilation under the relevant config, and runtime probe logs from the bus/device registration path.
