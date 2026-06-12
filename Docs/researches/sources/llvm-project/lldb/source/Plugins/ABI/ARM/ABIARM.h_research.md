# Research: sources/llvm-project/lldb/source/Plugins/ABI/ARM/ABIARM.h

## Purpose
Declares the lightweight ARM ABI plugin aggregator class used to expose lifecycle hooks for all ARM ABI variants in this plugin directory.

## Important APIs/data structures
`ABIARM` is a small class with two static methods: `Initialize` and `Terminate`. It has no instance state, inheritance, or virtual API surface.

## Control flow
The implementation calls concrete ABI plugin lifecycle methods. Consumers only need the static lifecycle entry points; no `CreateInstance` is declared here because ABI selection is delegated to `ABISysV_arm` and `ABIMacOSX_arm`.

## Dependencies
The header has only an include guard and no external includes. This keeps it independent from LLDB internals and limits compile-time coupling.

## Integration points
`ABIARM.cpp` includes this header and is listed in the ARM ABI plugin target. The class is part of LLDB's plugin initialization layer, not the runtime ABI factory itself.

## Risks
The class name can be mistaken for a concrete ABI provider, but it does not implement `lldb_private::ABI`. Any new ARM ABI variant requires implementation changes in the `.cpp`, not this header alone.

## Test/build signals
Compile signals are minimal: the header must be includable and match the implementation signatures. Runtime behavior is verified indirectly by concrete ARM ABI plugin registration.
