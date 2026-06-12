# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/unaligned-watchpoint/main.c

## Purpose
This C fixture creates an unaligned byte watch inside a union while writes occur through the union's wider integer member.

## Important APIs/Data Structures
The key data structure is a local union with `uint8_t buf[8]` and `uint64_t val` members inside `main`.

## Control Flow
`main` initializes `a.val`, prints a breakpoint marker, writes `UINT64_MAX` to the full `uint64_t`, then loops five times writing `a.val = i` and printing the value. A watchpoint on `a.buf[2]` should fire on wide writes that overlap the byte.

## Dependencies
Depends on `stdint.h` and `stdio.h`.

## Integration Points
Built by the local makefile and driven by `TestUnalignedWatchpoint.py`, which sets `watchpoint set variable a.buf[2]` after stopping at the marker.

## Risks
- Store width and union layout are essential to the unaligned-overlap scenario.
- Moving the marker comment breaks the breakpoint.
- Changing loop writes changes expected hit counts.

## Test and Build Signals
- C compilation succeeds.
- LLDB maps wide-store watchpoint traps back to the byte watchpoint.
