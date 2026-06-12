# Research: sources/linux/drivers/i3c/internals.h

## Purpose
This private header shares internal I3C core helpers between the public device API implementation and the master/bus implementation.

## Important APIs/Data Structures
- Runtime PM helpers: `i3c_bus_rpm_get()`, `i3c_bus_rpm_put()`, and `i3c_bus_rpm_ibi_allowed()`.
- Bus locking helpers: `i3c_bus_normaluse_lock()` and `i3c_bus_normaluse_unlock()`.
- Locked device operations: SETDASA, private transfers, IBI enable/disable/request/free.
- FIFO helpers: `i3c_writel_fifo()` and `i3c_readl_fifo()` move byte buffers through 32-bit MMIO FIFOs while handling trailing partial words.

## Control Flow
The header itself has no standalone runtime flow. Inline FIFO helpers first use `writesl()` or `readsl()` for complete 32-bit words, then copy any remaining 1-3 bytes through a temporary word. The comments note that `writesl()`/`readsl()` preserve FIFO byte ordering on big-endian targets.

## Dependencies
- Includes `linux/i3c/master.h` for core descriptor and bus types.
- Includes `linux/io.h` for FIFO MMIO accessors.
- The declared functions are implemented primarily in `master.c`.

## Integration Points
- `device.c` uses these declarations to expose safe public APIs while leaving locking-sensitive behavior in `master.c`.
- Hardware master drivers use the FIFO helpers for controller TX/RX FIFOs.

## Risks
- Pointer arithmetic on `void *` buffers depends on kernel C extensions.
- FIFO helpers assume the target FIFO consumes or produces 32-bit words with the expected byte ordering.
- Callers must already satisfy locking requirements for the locked device helpers; this header does not enforce them.

## Test/Build Signals
- Build all I3C core and master files that include the header.
- Test FIFO helpers indirectly through controller drivers with transfer lengths not divisible by four and on big-endian-capable builds if available.
