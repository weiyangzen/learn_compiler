# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/MachException.cpp

## Purpose
`MachException.cpp` implements debugserver's Mach exception receive, decode, reply, save/restore, logging, and stop-info translation logic. It connects MIG exception callbacks to `MachException::Message::Data` and maps Mach exceptions into debugger stop reasons.

## Important APIs and Data Structures
- `AppendExceptionData()` safely copies possibly unaligned Mach exception data into a vector.
- MIG callback entry points: `catch_mach_exception_raise`, `catch_mach_exception_raise_state`, and `catch_mach_exception_raise_state_identity`.
- `MachException::Message::Receive()` receives an exception message with `mach_msg`.
- `CatchExceptionRaise()` invokes `mach_exc_server` to decode a received message into `state`.
- `Reply(MachProcess *, int signal)` sends the reply message and updates soft signals through `ptrace(PT_THUPDATE)`.
- `Data::GetStopInfo()` fills `DNBThreadStopInfo`, including ARM64 watchpoint recognition.
- `PortInfo::Save()` and `Restore()` capture and restore task exception ports.
- `Name()` and `ExceptionMask()` convert between Mach exception constants and text names/masks.

## Control Flow
An exception thread receives a Mach message into `Message::exc_msg`, then calls `CatchExceptionRaise()`. The MIG server dispatches to a callback, which writes into the global `g_message` pointer if the task matches or if an exec-related SIGTRAP requires task-port handoff. Later, `Reply()` optionally adjusts a soft signal with `ptrace`, then sends the prepared reply with `mach_msg`. Stop-info generation translates stored exception type/data into debugger-facing reason fields and descriptions.

## Dependencies
The file includes `MachException.h`, `DNB.h`, `DNBError.h`, `DNBLog.h`, `MachProcess.h`, `SysSignal.h`, `<cerrno>`, `<inttypes.h>`, `<sys/ptrace.h>`, and `<sys/types.h>`. It depends on Mach exception APIs, MIG-generated `mach_exc_server`, ptrace, and debugserver stop-info definitions.

## Integration Points
`MachProcess` owns collections of `MachException::Message`, calls reply handling, and supplies task/process identity. `MachThread` stop reporting uses `Data::GetStopInfo()` results through debugserver's public stop-info structures. Logging integrates with `DNBLog` exception masks.

## Risks
- `g_message` is a global pointer and the file notes it would require synchronization if multiple exceptions were decoded simultaneously.
- `Data::IsBreakpoint()` reads `exc_data[0]` for software exceptions without checking `exc_data` size.
- `GetStopInfo()` copies all exception data into a fixed stop-info array without an apparent local bound check against that array's capacity.
- `Reply()` asserts that a pid was found for soft-signal update, but production behavior still depends on `pid_for_task` and `ptrace` success.
- Exception mask compatibility depends on falling back from compile-time `EXC_MASK_ALL` to `PREV_EXC_MASK_ALL`.

## Test and Build Signals
Build signals include MIG exception server linkage, Mach headers, and ptrace constants. Behavioral testing should cover receive timeouts, decode success/failure, soft signal mapping, exec SIGTRAP task-port switch, ARM64 watchpoint stop info, exception-port save/restore fallback, and name/mask conversion.
