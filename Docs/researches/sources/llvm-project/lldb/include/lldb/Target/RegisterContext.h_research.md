# Research: sources/llvm-project/lldb/include/lldb/Target/RegisterContext.h

## Purpose
`RegisterContext.h` defines LLDB's abstract interface for reading, writing, enumerating, converting, saving, and restoring registers for a thread stack frame. It also provides common helpers for PC/SP/FP/flags, generic register numbers, memory transfer, hardware breakpoints/watchpoints, and execution-context resolution.

## Important APIs/Data Structures
`RegisterContext` inherits `enable_shared_from_this` and `ExecutionContextScope`. Mandatory subclass APIs include `InvalidateAllRegisters`, register/register-set enumeration, `ReadRegister`, and `WriteRegister`.

Optional extension APIs include `ReadAllRegisterValues`, `WriteAllRegisterValues`, checkpoint-based save/restore, register-info reconfiguration, register-kind conversion, hardware breakpoint/watchpoint controls, hardware single-step, and register-value memory read/write helpers.

Convenience APIs include `GetRegisterInfoByName`, `GetRegisterInfo`, `GetPC`, `SetPC`, `GetSP`, `SetSP`, `GetFP`, `SetFP`, `GetReturnAddress`, `GetFlags`, unsigned read/write helpers, `ConvertBetweenRegisterKinds`, stop ID accessors, and `GetPCForSymbolication`.

State consists of a `Thread &`, concrete frame index, and stop ID.

## Control Flow
Consumers ask a stack frame for its register context, then use generic helpers that translate generic register kinds to LLDB register numbers and delegate to subclass read/write operations. `InvalidateIfNeeded` compares process stop state and invalidates cached registers when needed. Save/restore paths use raw data buffers or `RegisterCheckpoint` objects.

For symbolication, PC retrieval may adjust return addresses based on whether the frame behaves like the zeroth/currently executing frame.

## Dependencies
The header depends on `ExecutionContextScope` and LLDB private register/thread/target declarations. It uses `RegisterInfo`, `RegisterSet`, `RegisterValue`, `RegisterCheckpoint`, `Address`, `Status`, and LLDB register kind and thread identifiers.

## Integration Points
Concrete register contexts are implemented by process plugins, ABI plugins, core-file readers, unwinders, and architecture-specific code. `StackFrame` uses this interface for frame PC/CFA/register values. Breakpoint/watchpoint logic and expression evaluation use register context operations for hardware controls and state restoration.

## Risks
Register numbering conversion is architecture- and backend-sensitive; wrong mappings can corrupt PC/SP/FP or make unwinding fail. Mid-stack frames may not have volatile registers, so callers must respect unavailable register results. Stop-ID invalidation bugs can expose stale register values after resume.

Hardware breakpoint/watchpoint methods default to unsupported; code must check returned capabilities. `ReadAllRegisterValues` must produce coherent state, which can be disruptive for stopped-in-kernel or remote targets.

## Test/Build Signals
Tests should cover register enumeration, named/generic lookup, PC/SP/FP read/write, register kind conversion, stop ID invalidation, checkpoint save/restore, copy between contexts, memory read/write of register values, hardware breakpoint/watchpoint unsupported and supported paths, and symbolication PC behavior for frame zero versus caller frames.
