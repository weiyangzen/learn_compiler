# Research: sources/llvm-project/lldb/source/Target/RegisterContext.cpp

## Purpose
`RegisterContext.cpp` implements common register-context behavior shared by live, core, and unwind register contexts. It provides generic register accessors, register-kind conversion, PC/SP/FP helpers, register checkpoint helpers, memory transfer helpers, and default no-op hardware breakpoint/watchpoint behavior.

## Important APIs and Data Structures
- `RegisterContext(Thread &, uint32_t)` stores the owning thread, concrete frame index, and process stop id.
- `InvalidateIfNeeded` compares cached stop id with `Process::GetStopID` and calls `InvalidateAllRegisters` when stale or forced.
- `GetRegisterInfoByName`, `GetRegisterInfo`, `GetRegisterName`, and `ConvertRegisterKindToRegisterNumber` map names/kinds to `RegisterInfo`.
- Generic register helpers include `GetPC`, `SetPC`, `GetPCForSymbolication`, `GetSP`, `SetSP`, `GetFP`, `SetFP`, `GetReturnAddress`, `GetThreadPointer`, and `GetFlags`.
- `ReadRegisterAsUnsigned` and `WriteRegisterFromUnsigned` wrap `ReadRegister`/`WriteRegister` using `RegisterValue`.
- `CopyFromRegisterContext` copies non-derived registers between contexts for the same thread.
- `ReadRegisterValueFromMemory` and `WriteRegisterValueToMemory` translate between process memory and register values with process byte order.
- `CalculateTarget`, `CalculateProcess`, `CalculateThread`, and `CalculateExecutionContext` connect this object to LLDB's execution-context system.

## Control Flow
Most public helpers first map a generic or requested register kind to LLDB's register index and then delegate to subclass-implemented `ReadRegister` or `WriteRegister`. PC reads are normalized through `Target::GetOpcodeLoadAddress`; PC writes update the associated stack frame's cached PC when possible or clear thread stack frames. Register invalidation is stop-id driven. Memory transfer helpers validate sizes, read or write process memory, and use `RegisterValue` conversion routines to honor byte order. Hardware breakpoint/watchpoint functions return unsupported defaults unless subclasses override them.

## Dependencies
- `Thread`, `Process`, `Target`, `StackFrame`, and `ExecutionContext` provide ownership and context.
- `RegisterInfo`, `RegisterSet`, `RegisterValue`, `Scalar`, `DataExtractor`, and endian utilities provide register metadata and value conversion.
- `Args::StringToGenericRegister` prioritizes generic names over architecture-specific aliases.

## Integration Points
- Architecture/process plugins subclass `RegisterContext` and implement register enumeration plus raw reads/writes.
- Stack frame code uses `SetPC` and `GetPCForSymbolication` to keep frame identity and symbol lookup coherent.
- Expression evaluation and variable location evaluation use execution-context calculation and memory/register transfer helpers.
- Hardware breakpoint/watchpoint support is opt-in through platform-specific overrides.

## Risks
- Register name lookup compares `reg_info->name` and `alt_name`; invalid/null metadata from subclasses can cause fragile behavior.
- `CopyFromRegisterContext` assumes register-set shape equality and same thread id but still falls back to frame-zero values when a source register cannot be reconstructed.
- Memory transfer helpers assume process byte order matches register memory representation.
- PC symbolication subtracts one for non-zeroth frames; incorrect `BehavesLikeZerothFrame` behavior in subclasses can skew symbol lookup.

## Test/Build Signals
- Tests should cover generic register mapping precedence, PC normalization, SetPC cache invalidation, and stop-id invalidation.
- Register-memory tests should cover equal, smaller, and oversized source/destination lengths and endian behavior.
- Subclass integration tests should verify register-kind conversion tables and unsupported hardware breakpoint/watchpoint defaults.
