# Research: sources/llvm-project/lldb/include/lldb/API/SBFunction.h

## Purpose
`SBFunction` exposes debug-info-backed function metadata through the SB API. It provides names, ranges, instructions, type, block, language, optimization state, and descriptive output.

## Important APIs/Data Structures
Important methods include `GetName`, `GetDisplayName`, `GetMangledName`, `GetBaseName`, `GetInstructions`, `GetStartAddress`, `GetEndAddress`, `GetRanges`, `GetArgumentName`, `GetPrologueByteSize`, `GetType`, `GetBlock`, `GetLanguage`, `GetIsOptimized`, equality operators, and `GetDescription`. Internally it wraps `lldb_private::Function *`.

## Control Flow
Symbol context or target lookups produce `SBFunction`. Clients inspect metadata or ask for disassembly through `GetInstructions`, optionally with a target.

## Dependencies
Includes `SBAddress.h`, `SBAddressRangeList.h`, `SBDefines.h`, and `SBInstructionList.h`; uses block/type/language/mangled-name internals.

## Integration Points
Integrated with `SBSymbolContext`, `SBFrame`, `SBModule`, `SBTarget`, and disassembly APIs.

## Risks
The raw function pointer means lifetime is owned elsewhere, generally by module/debug info. Optimized or stripped code can produce partial function metadata or absent argument names.

## Test/Build Signals
Tests should cover function lookup in debug and stripped binaries, ranges, disassembly, language reporting, optimized function flags, and equality across copied wrappers.
