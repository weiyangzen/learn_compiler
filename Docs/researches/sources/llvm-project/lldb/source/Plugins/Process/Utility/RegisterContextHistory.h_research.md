# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextHistory.h

## Purpose
Declares the fixed-PC historical register context.

## Important APIs/data structures
The class derives from `RegisterContext`, defines `SharedPtr`, declares standard register-context overrides, stores one register set, one PC register info, and `m_pc_value`.

## Control flow
The declaration exposes a normal register-context interface while the implementation intentionally supports only reading PC.

## Dependencies
Depends on LLDB `RegisterContext`, `SymbolContext`, and private type declarations.

## Integration points
Integrated by history-thread or synthetic-frame code that needs a PC-bearing context.

## Risks
The class is not a complete architecture context; consumers must tolerate unsupported operations and absent non-PC registers.

## Test/build signals
Build signals are override compatibility and construction from code that has a historical PC value.
