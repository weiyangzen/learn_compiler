# Research: sources/llvm-project/lldb/include/lldb/Host/common/NativeRegisterContext.h

## Purpose
Declares the abstract register access layer for a native thread.

## Important APIs and Data Structures
`NativeRegisterContext` exposes register counts, register metadata, register sets, single/all register read-write APIs, expedited register selection, hardware breakpoint/watchpoint slots, memory-tag support, and helpers for register lookup by name or LLDB register kind. `ExpeditedRegs` controls minimal versus full stop-packet register sets.

## Control Flow
A `NativeThreadProtocol` owns or returns a concrete register context. LLDB asks for metadata, reads or writes registers, and optional hardware debug methods dispatch to platform register implementations; default methods return unsupported or zero capacity where hardware features are absent.

## Dependencies
Depends on `NativeWatchpointList`, LLDB register metadata types, data buffers, `Status`, and native thread forward declarations.

## Integration Points
Integrates native threads with stop packet generation, expression evaluation, unwinding, breakpoint/watchpoint installation, and architecture-specific register plugins.

## Risks
Register numbering and kind mapping are high-risk because ABI, DWARF, EHFrame, and generic register numbers must line up. Partial writes and unsupported hardware debug slots must be reported accurately.

## Test/Build Signals
Signals include register read/write tests, gdb-remote stop-packet tests, architecture-specific native plugin tests, and hardware breakpoint/watchpoint coverage.
