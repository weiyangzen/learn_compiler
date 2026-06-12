# Research: sources/llvm-project/lldb/include/lldb/API/SBInstruction.h

## Purpose
`SBInstruction` is the public representation of a single disassembled instruction. It exposes address, textual assembly pieces, byte data, branch/breakpoint characteristics, emulation helpers, and variable annotations.

## Important APIs/Data Structures
Key methods are `GetAddress`, `GetMnemonic`, `GetOperands`, `GetComment`, `GetControlFlowKind`, `GetData`, `GetByteSize`, `DoesBranch`, `HasDelaySlot`, `CanSetBreakpoint`, `Print`, `GetDescription`, `EmulateWithFrame`, `DumpEmulation`, `TestEmulation`, and `GetVariableAnnotations`. It stores `std::shared_ptr<InstructionImpl>`.

## Control Flow
An `SBInstructionList` creates or owns instruction wrappers. Clients pass an `SBTarget` for architecture-specific formatting/data and may emulate against an `SBFrame`.

## Dependencies
Includes `SBData.h`, `SBDefines.h`, and `<cstdio>`. It uses target, address, stream, frame, structured-data, disassembler, and instruction shared pointers.

## Integration Points
Connected to `SBFunction`, `SBSymbol`, `SBTarget` disassembly, frame emulation, and structured annotations for debug variable locations.

## Risks
The header warns the underlying instruction implementation is unsettled. Formatting and emulation are architecture-dependent, and annotations require accurate debug info.

## Test/Build Signals
Tests should cover disassembly text, branch classification, breakpoint eligibility, byte extraction, instruction descriptions, emulation on supported architectures, and structured variable annotation schema.
