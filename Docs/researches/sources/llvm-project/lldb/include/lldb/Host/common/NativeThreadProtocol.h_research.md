# Research: sources/llvm-project/lldb/include/lldb/Host/common/NativeThreadProtocol.h

## Purpose
Declares the abstract thread object used by native process implementations.

## Important APIs and Data Structures
`NativeThreadProtocol` exposes thread name, state, register context, stop reason, thread id, parent process, watchpoint and hardware-breakpoint operations, and optional siginfo access through an LLVM memory buffer.

## Control Flow
Concrete process plugins create thread objects during `UpdateThreads`; clients query stop state and register context through the process thread list. Hardware debug requests flow from process-level APIs down to per-thread implementations when the architecture requires thread-local debug registers.

## Dependencies
Depends on `NativeRegisterContext`, `NativeProcessProtocol`, debug stop info, LLDB ids/state types, `Status`, and LLVM error/memory-buffer support.

## Integration Points
Connects process state management, register access, gdb-remote thread reporting, stop-reason formatting, and low-level hardware debug programming.

## Risks
Thread lifetime is tied to process update cycles, so stale references and racing thread exits are risks. Stop-reason and siginfo defaults must not imply support on platforms that cannot provide it.

## Test/Build Signals
Signals include thread-list update tests, stop reason tests, register tests, and native watchpoint/hardware-breakpoint tests.
