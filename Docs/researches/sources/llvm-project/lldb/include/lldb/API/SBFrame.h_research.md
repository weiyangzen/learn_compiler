# Research: sources/llvm-project/lldb/include/lldb/API/SBFrame.h

## Purpose
`SBFrame` is the public API view of a stack frame. It exposes frame identity, register/value lookup, symbol context, expression evaluation, source location, disassembly, and frame navigation data.

## Important APIs/Data Structures
Core APIs include `GetFrameID`, `GetPC`, `SetPC`, `GetSP`, `GetFP`, `GetPCAddress`, `GetSymbolContext`, `GetModule`, `GetCompileUnit`, `GetFunction`, `GetSymbol`, `GetBlock`, `GetLineEntry`, `GetThread`, `Disassemble`, `GetVariables`, `GetRegisters`, `FindRegister`, `FindVariable`, `FindValue`, and `EvaluateExpression`. It wraps a stack-frame shared pointer exposed through protected `GetFrameSP`/`SetFrameSP`.

## Control Flow
Clients obtain frames from `SBThread`, then inspect location and variables or evaluate expressions using optional `SBExpressionOptions`. The frame can also be cleared or compared with another frame.

## Dependencies
Includes `SBDefines.h` and `SBValueList.h`; uses many SB types including module, compile unit, function, symbol, block, thread, line entry, stream, variables options, and structured data.

## Integration Points
It is central to `SBThread`, `SBExecutionContext`, expression evaluation, variable display, source manager, and scripting bridges.

## Risks
Frames become stale when a process resumes or unwinds. Expression evaluation can run code, alter stop state, or fail if the process is running. Deprecated overloads and formatting overloads must remain ABI-compatible.

## Test/Build Signals
Tests should cover valid/stale frames, PC mutation, variable/register lookup, expression options, inlined/artificial/synthetic frame flags, and formatted descriptions.
