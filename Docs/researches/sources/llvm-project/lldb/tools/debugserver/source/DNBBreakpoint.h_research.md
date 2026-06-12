# Research: sources/llvm-project/lldb/tools/debugserver/source/DNBBreakpoint.h

## Purpose

`DNBBreakpoint.h` declares debugserver's breakpoint/watchpoint record and collection classes. It models software breakpoints, hardware breakpoints, and watchpoints, including saved opcode bytes and hardware resource indices.

## Important APIs and Data Structures

- `DNBBreakpoint` stores address, byte size, saved opcode bytes, enabled state, hardware preference/index, watchpoint flags, and a retain count.
- `IntersectsRange` detects overlap between an enabled software breakpoint trap and a memory range.
- `SetIsWatchpoint`, `IsBreakpoint`, `IsWatchpoint`, `WatchpointRead`, and `WatchpointWrite` distinguish watchpoints from breakpoints.
- `DNBBreakpointList` stores a `std::map<nub_addr_t, DNBBreakpoint>` and exposes add/remove/find/disable/dump helpers.

## Control Flow

The header itself has no executable control flow, but it defines how breakpoint state is queried and mutated. `DNBBreakpointList` users add entries by address, find them by address or hardware index, detect overlap with memory reads, remove software trap bytes from buffers, and disable/remove breakpoints or watchpoints through `MachProcess`.

## Dependencies

The header depends on Mach headers, C++ containers, and `DNBDefs.h` for nub types and watchpoint flags. It forward-declares `MachProcess` to avoid pulling in full process definitions.

## Integration Points

`MachProcess` uses these classes to manage debugger breakpoints and watchpoints. Memory read paths use `RemoveTrapsFromBuffer` so clients see original instruction bytes instead of inserted software traps. Remote packet handlers reach this functionality through DNB breakpoint/watchpoint APIs.

## Risks

Address arithmetic can overflow if invalid ranges are passed. `m_opcode` is fixed at 8 bytes, so larger software trap representations would not fit without changing the class. The retain count is manual and must stay consistent when multiple clients set a breakpoint at the same address.

## Test and Build Signals

Signals include successful software breakpoint insertion/removal, memory reads over breakpoint addresses returning saved opcode bytes, hardware breakpoint/watchpoint selection and clearing, overlapping breakpoint detection, and cleanup through disable/remove-all paths.
