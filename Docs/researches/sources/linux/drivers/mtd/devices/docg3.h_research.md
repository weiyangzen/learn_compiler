# Research: sources/linux/drivers/mtd/devices/docg3.h

## Purpose
This header defines the DiskOnChip G3 hardware contract for `docg3.c`: address-space layout, page/OOB geometry, ECC constants, register offsets, command and sequence values, status bits, private structures, logging macros, and trace events.

## Important APIs and Data Structures
- Layout constants: `DOC_LAYOUT_PAGE_SIZE`, `DOC_LAYOUT_OOB_SIZE`, `DOC_LAYOUT_PAGES_PER_BLOCK`, `DOC_LAYOUT_NBPLANES`, and related offsets.
- ECC constants: BCH parameters `DOC_ECC_BCH_M`, `DOC_ECC_BCH_T`, primitive polynomial, ECC size, and covered byte counts.
- Register and command definitions for ASIC mode, flash control, ECC configuration, protection, DPS keys, read address, power mode, and flash sequences.
- Private structures: `struct docg3_cascade` and `struct docg3`.
- Trace event: `TRACE_EVENT(docg3_io, ...)`.

## Control Flow
The header has no standalone runtime flow, but its constants drive all read, write, erase, ECC, and power-management sequences in `docg3.c`. The trace event records register reads and writes from inline accessors in the C file.

## Dependencies
It includes MTD declarations and, for trace support, `<linux/tracepoint.h>` plus `trace/define_trace.h`. The header is designed to be included by `docg3.c` with `CREATE_TRACE_POINTS` defined.

## Integration Points
`docg3.c` depends on this header for every hardware interaction. The Makefile's `CFLAGS_docg3.o += -I$(src)` supports trace include lookup because `TRACE_INCLUDE_FILE` is set to `docg3`.

## Risks
Register constants and sequence values are reverse-engineered hardware details; incorrect edits can make the flash inaccessible or corrupt data. Geometry constants define MTD size, erase size, OOB layout, and ECC coverage, so they must remain consistent as a set. Trace include placement is sensitive because the trace section must remain outside the include guard.

## Test and Build Signals
Build signals include successful tracepoint generation and DOCG3 driver compilation. Runtime signals are visible `docg3_io` trace events for register access, correct OOB layout behavior, and proper interpretation of status/protection bits in debugfs and sysfs paths.
