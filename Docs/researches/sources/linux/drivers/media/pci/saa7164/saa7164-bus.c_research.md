# Research: sources/linux/drivers/media/pci/saa7164/saa7164-bus.c

## Purpose

This file implements the low-level PCIe firmware message bus for SAA7164. The bus is a pair of ring buffers in PCI/MMIO address space: a set/command ring written by the host and a get/response ring read by the host. It initializes ring metadata, verifies ring positions, writes command messages with optional payloads, and reads or peeks response messages.

## Important APIs and data structures

- `struct tmComResBusInfo` in `dev->bus` stores ring pointers, sizes, max request size, register offsets for read/write positions, and a mutex.
- `struct tmComResInfo` is the message header containing id, flags, size, command, control selector, and sequence number.
- `saa7164_bus_setup()` computes bus ring pointers and position register offsets from firmware descriptors.
- `saa7164_bus_set()` writes a message and payload into the set ring.
- `saa7164_bus_get()` peeks or consumes a message and payload from the get ring.

## Control flow

Setup initializes the bus mutex, sets type and max request size, maps command and response rings relative to `dev->bmmio`, assigns fixed buffer block sizes, and computes position-register offsets from interface descriptor BAR location.

`saa7164_bus_set()` validates the message, size, and payload pointer, locks the bus, computes free ring space from firmware read/write positions, waits up to `SAA_BUS_TIMEOUT` milliseconds for enough space, converts message fields to little endian, copies the header and payload with wraparound handling, updates the set write position, restores CPU-endian fields, unlocks, and verifies ring state.

`saa7164_bus_get()` validates expected message metadata, locks the bus, checks whether the response ring is empty, reads the message header with wraparound handling, converts it from little endian, optionally returns after a peek, verifies that the response matches the expected header, reads the payload with wraparound handling, updates the get read position, unlocks, and verifies the bus.

## Dependencies

The file depends on `saa7164.h` for device structures, MMIO helpers, constants, error codes, and firmware descriptor layouts. It uses mutexes, `memcpy_toio()`, `memcpy_fromio()`, delays, and kernel logging.

## Integration points

- `saa7164-cmd.c` builds command/response sequencing on top of `saa7164_bus_set()` and `saa7164_bus_get()`.
- `saa7164-api.c` indirectly uses this file for every firmware control transaction.
- Firmware/core initialization must populate `dev->busdesc`, `dev->intfdesc`, and `dev->bmmio` before `saa7164_bus_setup()`.

## Risks

- `saa7164_bus_verify()` intentionally calls `BUG()` if ring positions exceed ring sizes; corrupt firmware state can crash the kernel.
- Ring wrap code is complex and sensitive to off-by-one boundary cases, especially when headers or payloads cross the end of the ring.
- `saa7164_bus_set()` busy-waits with `mdelay(1)` until ring space is available.
- Message matching in `saa7164_bus_get()` requires caller-provided expected fields; mismatches can leave responses on the ring or consume unexpected data depending on caller behavior.
- Pointer arithmetic on `void *` payloads appears in higher layers and depends on compiler extensions.

## Test/build signals

Build signals are clean compilation of MMIO copy and endian conversion logic. Runtime signals include valid bus dumps, ring positions staying within bounds, successful command/response traffic under wraparound, no bus timeouts, no unexpected message mismatches, and no `BUG()` from bus verification.
