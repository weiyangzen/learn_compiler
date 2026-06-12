# Research: sources/linux/drivers/accessibility/speakup/speakup_acnt.h

## Purpose
- Provides Accent-specific I/O extent, clear command, and status-byte definitions shared by the Accent PC-family Speakup drivers.
- It captures device protocol constants rather than any executable control logic.

## Important APIs/Data Structures
- Important macros are `SYNTH_IO_EXTENT`, `SYNTH_CLEAR`, `SYNTH_READABLE`, `SYNTH_WRITABLE`, `SYNTH_QUIET`, `SYNTH_FULL`, `SYNTH_ALMOST_EMPTY`, and `SYNTH_SPEAKING`.
- These constants let the Accent drivers interpret hardware status reads and decide when to write, flush, or pause speech output.

## Control Flow
- The header has no runtime flow; its macros are compiled into `speakup_acntpc.c` and `speakup_acntsa.c` probe, flush, and catch-up paths.
- In practice it controls branching on port status and encodes the exact bytes that mean quiet, full, or writable on this hardware family.

## Dependencies
- It is standalone aside from the normal preprocessor context and the drivers that include it.
- Correctness depends on these magic values matching the actual Accent device protocol implemented by the hardware.

## Integration Points
- The file is the shared protocol description for the Accent-specific synth drivers, allowing those modules to refer to stable symbolic names instead of open-coded bit tests and control values.
- It keeps hardware-specific literals out of the larger transport and core layers.

## Risks
- All risks are concentrated in the magic numbers: a single wrong bit mask or control byte would make probe, full-buffer detection, or flushing unreliable while still compiling cleanly.
- Because the file is declarative, regressions show up only when exercising real Accent hardware or faithful emulation.

## Test/Build Signals
- Build success just means the synth drivers still include the header cleanly.
- Runtime confidence comes from Accent probe and catch-up behavior correctly identifying writable/full states and sending the documented clear command.
