# Research: sources/linux/samples/user_events/Makefile

## Purpose
Build the user_events sample program.

## Important APIs/Data Structures
Uses ordinary make rules for `example` and `example.o`, with `CFLAGS` adding `-Wl,-no-as-needed`, `-Wall`, and `../../usr/include`.

## Control Flow
The explicit target links `example` from `example.o`.

## Dependencies
Depends on exported `linux/user_events.h` and system compiler/linker.

## Integration Points
Connects `example.c` to a standalone sample build rather than Kbuild `userprogs-always-y`.

## Risks
Relative include path assumes the sample is built from the expected directory.

## Test/Build Signals
Successful `make` produces `example`.
