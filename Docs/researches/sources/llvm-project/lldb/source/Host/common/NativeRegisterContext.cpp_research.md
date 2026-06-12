# Research: sources/llvm-project/lldb/source/Host/common/NativeRegisterContext.cpp

## Purpose
`NativeRegisterContext.cpp` implements common register lookup, generic register access, register-memory transfer helpers, default hardware debug stubs, and expedited-register selection for native thread backends.

## Important APIs and Data Structures
`NativeRegisterContext` stores a reference to `NativeThreadProtocol`. Important methods include `GetRegisterInfoByName`, `GetRegisterInfo`, `GetRegisterName`, `GetRegisterSetNameForRegisterAtIndex`, generic `GetPC`/`SetPC`/`GetSP`/`SetSP`/`GetFP`/`SetFP`, `ReadRegisterAsUnsigned`, `WriteRegisterFromUnsigned`, hardware breakpoint/watchpoint APIs, `ReadRegisterValueFromMemory`, `WriteRegisterValueToMemory`, `ConvertRegisterKindToRegisterNumber`, and `GetExpeditedRegisters`.

## Control Flow
Name lookup first maps names like `pc`, `sp`, and `fp` through generic register names, then scans architecture-specific register names and aliases. Generic register access converts a register kind/number to a concrete register index and forwards to virtual `ReadRegister` or `WriteRegister`. Hardware debug methods default to unsupported values. Memory transfer helpers validate register info and sizes, read or write process memory through the owning thread's process, and use `RegisterValue` to convert according to process byte order. Expedited register selection returns generic PC/SP/FP/RA where available for minimal mode or the first register set for full mode.

## Dependencies
The file depends on `NativeProcessProtocol`, `NativeThreadProtocol`, `RegisterValue`, register metadata types, LLDB logging, and `PosixApi`.

## Integration Points
Native thread implementations return a register context for breakpoint handling, watchpoint support, stop packets, and memory/register commands. `NativeProcessProtocol` uses this class to query hardware debug capacity and fix up PC after breakpoints.

## Risks
Hardware debug methods are stubs unless overridden, so platform subclasses must implement them to avoid silently reporting no support. `WriteRegisterFromUnsigned` asserts non-null register info but also returns an error if null, making debug and release behavior different. Register set lookup assumes LLDB register kind entries match register set numbers.

## Test/Build Signals
Tests should cover generic and alias name lookup, kind-to-register conversion, PC/SP/FP/RA access, unsigned read/write failure paths, memory-register transfer with endian and size differences, expedited register lists, and platform overrides for hardware debug support.
