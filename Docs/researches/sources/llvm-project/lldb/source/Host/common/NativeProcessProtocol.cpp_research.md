# Research: sources/llvm-project/lldb/source/Host/common/NativeProcessProtocol.cpp

## Purpose
`NativeProcessProtocol.cpp` implements architecture-independent native process behavior for LLDB's low-level debugging backends. It handles process state, thread lookup, watchpoints, hardware breakpoints, software breakpoints, trap PC fixups, memory reads hiding breakpoints, C-string reads, signal ignore lists, and delegate notifications.

## Important APIs and Data Structures
`NativeProcessProtocol` stores pid, delegate, terminal fd, process state, exit status, thread list, watchpoint list, hardware breakpoint map, software breakpoint map, stop id, and ignored signals. Important APIs include `Interrupt`, `IgnoreSignals`, `GetExitStatus`, `SetExitStatus`, thread lookup methods, `SetWatchpoint`, `RemoveWatchpoint`, `SetHardwareBreakpoint`, `RemoveHardwareBreakpoint`, `SetSoftwareBreakpoint`, `RemoveSoftwareBreakpoint`, `EnableSoftwareBreakpoint`, `GetSoftwareBreakpointTrapOpcode`, `FixupBreakpointPCAsNeeded`, `ReadMemoryWithoutTrap`, `ReadCStringFromMemory`, `GetState`, and `SetState`.

## Control Flow
Construction initializes the delegate. State changes update `m_state`, optionally bump `m_stop_id`, and synchronously notify delegates. Watchpoint and hardware breakpoint setters refresh threads, apply the operation to every thread, and roll back previously modified threads if one fails. Software breakpoint setup reads original opcodes, writes architecture-specific trap opcodes, verifies the write, and records saved bytes. Removal erases the map entry first, validates current memory, restores saved bytes if needed, and verifies restoration. PC fixup checks whether the stopped PC should be decremented by trap size for architectures that report PC after the trap. `ReadMemoryWithoutTrap` overlays saved opcodes over live breakpoint traps in the caller's buffer.

## Dependencies
The file depends on `NativeBreakpointList`, `NativeRegisterContext`, `NativeThreadProtocol`, `NativeWatchpointList`, LLDB `State`, `Status`, logging, `Host`, and LLVM process/page-size helpers. Architecture decisions use LLVM triples from `GetArchitecture()`.

## Integration Points
Platform native process implementations derive from this protocol and supply memory IO, thread updates, signaling, architecture, and register access. Debug-server style backends rely on this common code for breakpoint and watchpoint semantics.

## Risks
Default memory-tag and memory-region methods return not implemented. Hardware breakpoint removal returns only the last thread error and always erases the map. `ReadCStringFromMemory` computes `string_size = total_bytes_read - 1`, so callers must pass sensible nonzero max sizes and handle read failures. Breakpoint opcode support is architecture-specific; unsupported architectures return errors or hit unreachable paths.

## Test/Build Signals
Tests should cover software breakpoint set/remove and verification failures, PC fixup by architecture, read-memory-without-trap overlap cases, watchpoint and hardware-breakpoint rollback, state notification and stop id bumps, C-string reads across page boundaries, and unsupported architecture behavior.
