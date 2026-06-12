# Research: sources/linux/drivers/staging/fbtft/fbtft-io.c

## Purpose
`fbtft-io.c` implements low-level transfer helpers for FBTFT displays. It provides SPI write/read paths, 9-bit SPI emulation over 8-bit transfers, and GPIO-parallel write routines for 8-bit and 16-bit buses.

## Important APIs/data structures
- Exports `fbtft_write_spi()`, `fbtft_write_spi_emulate_9()`, `fbtft_read_spi()`, `fbtft_write_gpio8_wr()`, `fbtft_write_gpio16_wr()`, and `fbtft_write_gpio16_wr_latched()`.
- Uses `struct fbtft_par` for `spi`, `extra`, GPIO bus descriptors, framebuffer device logging, and debug flags.
- Uses `struct spi_transfer`/`struct spi_message` for SPI and `gpiod_set_value()` for parallel writes.

## Control flow
SPI writes build a single transfer and call `spi_sync()`. 9-bit emulation repacks command/data-tagged 16-bit source words into a byte stream, requiring `len` divisible by 8 and `par->extra` as scratch storage, then calls `spi_write()`. SPI reads optionally prepend a startbyte in a fixed 32-byte transmit buffer before `spi_sync()`. GPIO writes loop over each byte or word, toggle `/WR`, set data pins, and optionally skip unchanged data bits using static previous-value caches.

## Dependencies
Depends on SPI core, GPIO descriptor APIs, errno, export macros, and `fbtft.h` debug helpers. It is selected by `fbtft-core.c` when SPI or platform parallel transports are configured.

## Integration points
`fbtft_probe_common()` installs these helpers into `par->fbtftops.write` and `par->fbtftops.read` according to device transport. Higher-level register and video-memory writers call these callbacks indirectly through `fbtft_ops`.

## Risks
The GPIO optimization uses static previous-data variables, so only one optimized GPIO display can safely use these routines at a time, as noted in the file. `fbtft_write_spi()` returns `-1` rather than a specific errno when `par->spi` is missing. The latched 16-bit GPIO path is exported but unimplemented. 9-bit emulation requires correctly sized `par->extra` allocation by the caller.

## Test/build signals
Build signals are unresolved-symbol checks from FBTFT core and bus code. Runtime signals include DEBUG_WRITE/DEBUG_READ hex dumps, successful SPI transfers, and visible panel updates on SPI or GPIO-backed displays.
