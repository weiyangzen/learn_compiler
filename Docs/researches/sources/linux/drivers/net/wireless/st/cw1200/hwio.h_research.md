# Research: sources/linux/drivers/net/wireless/st/cw1200/hwio.h

## Purpose
This header defines CW1200 hardware register addresses, firmware download control layout, status codes, bit masks, and low-level hardware I/O helper prototypes.

## Important APIs/data structures
`struct download_cntl_t` models the bootloader download control area. Macros define firmware FIFO/control offsets, download status values, silicon cut ID addresses, APB address translation, ST90TDS register IDs, control/config bit masks, and inline 16/32-bit register/APB/AHB helpers. Public prototypes cover data queue I/O, register I/O, indirect reads, and APB writes.

## Control flow
Callers use generic byte-level functions for transport I/O, then inline helpers for typed little-endian access. Firmware loading uses the download control offsets/status codes. BH uses control-register bits for message length, wakeup, ready, and IRQ state. Hardware detection uses cut ID addresses.

## Dependencies
The header forward-declares `struct cw1200_common` and expects Linux integer, endian, BIT, and `offsetof` support via including contexts. Implementations are in `hwio.c`.

## Integration points
`fwio.c`, `bh.c`, bus frontends, and core release all include this header. It is the shared contract between hardware register semantics and transport-specific bus access.

## Risks
Incorrect constants can break boot, IRQ delivery, or frame transfer. The `cw1200_reg_read_16` inline masks with `0xfffff`, which is wider than 16 bits and should be treated carefully if changed. Inline helpers write outputs even if the underlying read fails, so callers should check return codes.

## Test/build signals
Build signals are clean use from firmware, BH, and bus modules. Runtime signals include correct silicon revision detection, firmware download status transitions, control register message length parsing, and successful IRQ enable/disable.
