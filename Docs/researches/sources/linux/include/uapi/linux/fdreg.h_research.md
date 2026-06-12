# Research: sources/linux/include/uapi/linux/fdreg.h

## Purpose
This header exposes floppy disk controller register offsets, status bits, command opcodes, DMA command codes, and controller version identifiers.

## Important APIs/Data Structures
It defines register selectors such as `FD_DOR`, `FD_STATUS`, `FD_DATA`, and `FD_DIR`, status bit masks `STATUS_*`, status register flags `ST0_*` through `ST3_*`, controller commands such as `FD_READ`, `FD_WRITE`, `FD_FORMAT`, `FD_SEEK`, `FD_SENSEI`, and FDC version constants such as `FDC_8272A`, `FDC_82077`, and `FDC_82078`.

## Control Flow
There is no C control flow. The constants describe the low-level command/status protocol used by floppy controller drivers and raw command tools.

## Dependencies
The file is self-contained.

## Integration Points
It complements `fd.h`, especially `FDRAWCMD` users that construct controller command bytes and decode returned status bytes. Kernel floppy driver code also uses these symbolic register and command names.

## Risks
These values are hardware protocol constants; changing them would break both kernel behavior and raw user tools. The version constants are ordered by capability assumptions, so adding or reclassifying IDs can affect feature detection logic.

## Test/Build Signals
Build coverage is simple inclusion. Runtime signal requires floppy controller tests or emulation that can issue commands and verify status decoding, DMA direction selection, and controller version detection.
