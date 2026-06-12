# Research: sources/libunwind/src/dwarf/Lpe.c

## Purpose
Instantiates the encoded-pointer decoding helper for the local libunwind build.

## Important APIs/Data Structures
Includes `<libunwind.h>` and `Gpe.c`, thereby compiling the local wrapper symbol for `dwarf_read_encoded_pointer()`.

## Control Flow
No separate runtime logic is introduced here beyond the included generic wrapper.

## Dependencies
Depends on `libunwind.h` and `Gpe.c`.

## Integration Points
Completes the local DWARF helper set so frame and EH metadata parsing can share the same encoded-pointer decoder symbol.

## Risks
Minimal local risk; substantive behavior lives in the included generic code and its inline helper dependencies.

## Test/Build Signals
Indirectly validated whenever local unwinding parses EH-frame encodings successfully.
