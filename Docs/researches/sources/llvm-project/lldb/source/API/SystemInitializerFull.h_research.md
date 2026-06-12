# Research: sources/llvm-project/lldb/source/API/SystemInitializerFull.h

## Purpose

`SystemInitializerFull.h` declares the full LLDB system initializer used internally by `SBDebugger`. It defines the class boundary for initializing all LLDB services needed by the full application rather than only common infrastructure.

## Important APIs and Data Structures

- `lldb_private::SystemInitializerFull` derives from `SystemInitializerCommon`.
- It declares a constructor, virtual destructor, `llvm::Error Initialize() override`, and `void Terminate() override`.

## Control Flow

The header only declares lifecycle entry points. Runtime control flow is implemented in `SystemInitializerFull.cpp`, where `Initialize()` extends common initialization and `Terminate()` unwinds the full LLDB stack.

## Dependencies

The header depends on `lldb/Initialization/SystemInitializerCommon.h` and LLVM error types inherited through that interface.

## Integration Points

`SBDebugger` and LLDB startup code use this type when the complete debugger stack, plugins, settings, and command infrastructure must be available.

## Risks

This class is documented as internal and should not become an external API contract. Changes to the virtual interface must remain synchronized with `SystemInitializerCommon` and `SystemInitializerFull.cpp`.

## Test/Build Signals

Build signals include successful compilation of API initialization code and correct override matching. Runtime signals are provided by full debugger initialization and termination tests rather than this declaration alone.
