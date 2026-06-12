# Research: sources/linux/drivers/fpga/microchip-spi.c

## Purpose
This SPI FPGA manager programs Microchip PolarFire devices over the slave SPI interface. It parses PolarFire image headers, skips non-bitstream header data, enters ISC/program mode, writes fixed-size frames, and releases the device back to operating mode.

## Important APIs/Data Structures
`struct mpf_priv` stores the SPI device, program-mode flag, and aligned one-byte tx/rx buffers. `mpf_ops` implements manager `state`, `initial_header_size`, `skip_header`, `parse_header`, `write_init`, `write`, and `write_complete`. Header parsing uses lookup table records to find the bitstream block and component-size block.

## Control Flow
`mpf_ops_parse_header()` may return `-EAGAIN` while requesting more header bytes, then computes `info->header_size` and total frame data size. `write_init` rejects partial reconfiguration, enables ISC via write-then-read, enters program mode, and marks `program_mode`. `write` requires 16-byte frame alignment and sends each frame behind `MPF_SPI_FRAME`. `write_complete` disables ISC, delays, sends release, and clears program mode.

## Dependencies
The file depends on SPI, FPGA manager core, unaligned little-endian accessors, poll helpers, OF/SPI matching, and the framework's header parsing support. It relies on the manager core honoring `skip_header` and `data_size`.

## Integration Points
It binds compatible `microchip,mpf-spi-fpga-mgr` and SPI id `mpf-spi-fpga-mgr`, registering `Microchip Polarfire SPI FPGA Manager`. Region or manager clients can supply full images, with header parsing handled by this driver.

## Risks
Header parsing trusts PolarFire block layout after minimal structural checks; malformed images can produce `-EFAULT`, `-EAGAIN`, or invalid data size. Status reads are double-sampled because the first byte may be inadequate; SPI violation/error bits abort. Partial reconfiguration is unsupported.

## Test/Build Signals
Build signals include SPI, OF, unaligned helpers, and FPGA manager support. Runtime signals include successful header parse, frame-aligned writes, no SPI violation/error bits, and state returning operating when not in program mode with zero status.
