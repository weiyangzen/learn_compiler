# Research: sources/linux/arch/powerpc/kernel/io.c

## Purpose
This file provides PowerPC implementations of port-style string I/O and memory-mapped I/O copy/set helpers. It supplies the architecture-specific semantics and ordering barriers used by generic drivers.

## Important APIs/data structures
- Port string helpers: `_insb`, `_outsb`, `_insw`, `_outsw`, `_insl`, `_outsl`.
- MMIO memory helpers: `_memset_io`, `_memcpy_fromio`, `_memcpy_toio`.
- Exported global: `isa_io_special`.
- Alignment helper macro: `IO_CHECK_ALIGN`.

## Control flow
- Each port input helper issues a leading memory barrier, repeatedly loads from the MMIO port, uses `eieio()` to preserve ordering, writes into the caller buffer, and finishes with a data dependency barrier.
- Output helpers issue a leading barrier, repeatedly store buffered values to the port, and end with a full barrier.
- `_memset_io`, `_memcpy_fromio`, and `_memcpy_toio` first handle unaligned prefix bytes, then operate in aligned 32-bit chunks, and finally clean up trailing bytes.
- The copy helpers use `eieio()` on reads from MMIO and barriers around the whole transfer to preserve device-visible ordering.

## Dependencies
- MMIO primitives and barrier macros from `asm/io.h`.
- Firmware/bug headers are included, though this file mainly uses generic barrier semantics and exported symbol support.

## Integration points
- Exported for use by generic driver code and other architecture-independent subsystems expecting these low-level I/O helpers.
- Works with the broader PowerPC I/O model that distinguishes port-space and MMIO semantics.

## Risks
- Device correctness depends on the exact barrier placement; weakening these semantics could break hardware subtly.
- Alignment handling is manual and performance-oriented, so off-by-one mistakes would be serious.
- `isa_io_special` is declared here but interpreted elsewhere, so cross-file assumptions matter.

## Test/build signals
- Runtime confidence comes from working MMIO/PIO drivers that use string I/O and bulk copy helpers.
- No dedicated tests are present in the file.
- Exported symbols imply link-time consumers across the tree.
