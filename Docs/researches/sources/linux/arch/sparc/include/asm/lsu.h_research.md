# Research: sources/linux/arch/sparc/include/asm/lsu.h

## Purpose
Defines bit masks for the SPARC64 Load/Store Unit control register.

## Important APIs/Data Structures
- Control bits for physical/virtual watchpoints, parity mask enables, MMU enable flags, and I/D cache enable flags.
- No functions or structs; purely a control-register bitfield header.

## Control Flow
Low-level CPU control or debug code composes LSU control-register values using these masks when enabling caches, MMUs, or watchpoints.

## Dependencies
- Includes `<linux/const.h>` for `_AC`.

## Integration Points
CPU setup, debug/watchpoint support, and low-level cache/MMU management on SPARC64 use these definitions.

## Risks
Wrong control bits would directly affect cache/MMU enablement or hardware watchpoints. This file has no abstraction layer to catch misuse.

## Test/Build Signals
Build signal is inclusion by low-level CPU setup code. Runtime signals are correct cache/MMU state and functional watchpoints.
