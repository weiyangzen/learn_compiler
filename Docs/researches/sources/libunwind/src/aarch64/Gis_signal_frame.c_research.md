# Research: sources/libunwind/src/aarch64/Gis_signal_frame.c

## Purpose
This file detects AArch64 signal-return frames so the unwinder can switch from normal DWARF stepping to signal-context recovery.

## Important APIs/Data Structures
- `unw_is_signal_frame(unw_cursor_t *)` is the public target-dependent query.
- `struct cursor`, `unw_addr_space_t`, and the accessor table are used to read instructions at the current IP.
- The return value is a frame-classification signal consumed by `Gstep.c`.

## Control Flow
The function reads instruction words near the current program counter through the installed accessors and compares them against known signal-trampoline patterns. Positive matches tell higher layers to treat the frame as a signal context instead of ordinary function unwind metadata.

## Dependencies
- Depends on `unwind_i.h` for cursor layout and accessor retrieval.
- Depends on architecture-specific instruction encoding knowledge rather than on DWARF data.
- Direct includes in the file: `"unwind_i.h"`.
- Locally defined functions or helpers include: `files`.

## Integration Points
- `Gstep.c` consults this function before attempting ordinary DWARF stepping.
- Signal-frame resume logic in `Gresume.c` depends on the same classification convention.
- The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant.

## Risks
- Instruction-pattern recognition is brittle across kernel, libc, or trampoline changes.
- A false positive or false negative here can either corrupt resume state or skip a recoverable frame.
- The listed source is 64 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant. Signal-frame behavior is normally validated by integration tests around signal delivery rather than by a unit test in this file.
