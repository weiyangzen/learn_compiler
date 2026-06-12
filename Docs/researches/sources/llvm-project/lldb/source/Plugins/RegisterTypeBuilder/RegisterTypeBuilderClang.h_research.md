# Research: sources/llvm-project/lldb/source/Plugins/RegisterTypeBuilder/RegisterTypeBuilderClang.h

## Purpose
Declares `RegisterTypeBuilderClang`, which creates compiler types for register bitfields using `TypeSystemClang`.

## Important APIs and Data Structures
Important APIs include plugin lifecycle methods, `CreateInstance`, `GetPluginName`, `GetPluginDescriptionStatic`, and `GetRegisterType`. The class stores a `Target &` used to access the scratch Clang type system.

## Control Flow
Callers request a register type by register name, `RegisterFlags`, and byte size. The implementation builds or reuses a Clang record type that represents the register fields.

## Dependencies
Depends on `RegisterTypeBuilder`, `Target`, `RegisterFlags`, and Clang type-system implementation in the source file.

## Integration Points
Integrates target register metadata with LLDB's type system so registers with named fields can be displayed as structured compiler types.

## Risks
The builder is target-bound and assumes a Clang scratch type system is available. Register names become type names, so collisions or invalid field names must be handled by the implementation/type system.

## Test/Build Signals
Build signals include override compatibility with `RegisterTypeBuilder`. Tests should request types for plain fields, enum fields, reused names, and different register sizes.
