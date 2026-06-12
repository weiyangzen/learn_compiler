# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/MachException.h

## Purpose
`MachException.h` declares the types used to save exception-port state, represent received Mach exceptions, and describe exception-handling actions for debugserver.

## Important APIs and Data Structures
- `MachMessage` is a union over `mach_msg_header_t` and a 1024-byte buffer.
- `PortInfo` stores exception masks, ports, behaviors, flavors, and count, with `Save(task)` and `Restore(task)`.
- `Data` stores task port, thread port, exception type, and exception data vector, with helpers `Clear`, `IsValid`, `SoftSignal`, `IsBreakpoint`, `Dump`, `DumpStopReason`, and `GetStopInfo`.
- `Message` contains incoming and reply Mach messages plus decoded `Data`; it can receive, catch, dump, and reply.
- `Action` describes matching criteria and action flags for forwarding or stopping on exceptions.
- Static helpers convert exception names and masks.

## Control Flow
The header defines a receive/decode/reply lifecycle. `Message::Receive` fills raw Mach message storage, `CatchExceptionRaise` decodes it through the MIG server, `Data` exposes stop interpretation, and `Reply` resumes or forwards the trapped thread.

## Dependencies
The header includes `<mach/mach.h>` and `<vector>`, and forward-declares `MachProcess`. It refers to `DNBThreadStopInfo` in method signatures through a forward struct declaration.

## Integration Points
`MachProcess` includes this header and stores exception messages, exception state, and reply logic as part of process control. Thread stop reason reporting depends on `Data::GetStopInfo`.

## Risks
- `MachMessage` has a fixed 1024-byte receive buffer; oversized messages would rely on Mach message behavior and error paths.
- `Data::IsBreakpoint()` assumes exception data is present for software exceptions.
- `Action` is declared but matching behavior is not present in this file set, so semantics depend on other code.
- The header uses raw Mach ports and raw vectors with no ownership semantics for ports.

## Test and Build Signals
Compile tests should verify Mach headers and stop-info declarations are available. Runtime tests should cover clear/valid transitions, soft-signal detection, breakpoint detection, raw message receive, and reply behavior via `MachException.cpp`.
