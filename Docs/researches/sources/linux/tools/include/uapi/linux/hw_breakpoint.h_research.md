# Research: sources/linux/tools/include/uapi/linux/hw_breakpoint.h

## Purpose

`hw_breakpoint.h` defines generic UAPI constants for hardware breakpoint/watchpoint length and access type selection.

## Important APIs and Data Structures

There are no structs. The first enum defines valid breakpoint lengths from `HW_BREAKPOINT_LEN_1` through `HW_BREAKPOINT_LEN_8`. The second enum defines access types: `HW_BREAKPOINT_EMPTY`, read, write, read-write, execute, and invalid read/write plus execute combination.

## Control Flow

There is no runtime flow. Consumers select a length and access mask when configuring architecture-specific hardware breakpoint facilities.

## Dependencies

The header is self-contained and uses only C enum constants.

## Integration Points

It integrates with ptrace/perf-style hardware breakpoint APIs and architecture register-set definitions that need a generic way to describe watchpoint size and trigger mode.

## Risks

Not every architecture supports every length or combination. `HW_BREAKPOINT_INVALID` documents the generic invalid mix of data access and execute, but architecture-specific validation still matters.

## Test and Build Signals

Signals include compiling userspace breakpoint tools, attempting each length/access combination through the relevant kernel API, and confirming unsupported combinations fail predictably.
