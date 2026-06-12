# Research: sources/llvm-project/lldb/include/lldb/Core/EmulateInstruction.h

## Purpose
`EmulateInstruction.h` defines LLDB's plugin interface for CPU instruction emulation. It supports unwind-plan generation, single-step breakpoint prediction, breakpoint trap emulation, and instruction effects modeled through memory/register callbacks.

## Important APIs/Data Structures
`EmulateInstruction` is a `PluginInterface` with architecture state, opcode/address fields, callback baton, and read/write memory/register callback slots. `Context` describes why a callback occurs using `ContextType`, `InfoType`, and a trivial `ContextInfo` union. `SingleStepBreakpointLocationsPredictor` wraps an emulator and computes breakpoint locations and sizes. `BreakpointLocations` is a vector of addresses.

## Control Flow
Clients find a plugin by architecture and supported instruction type, configure callbacks, call `ReadInstruction`, and then `EvaluateInstruction`. Emulation invokes callbacks with detailed contexts such as stack adjustment, register stores, relative branches, supervisor calls, arithmetic, or PC advancement. Helper methods read/write registers and memory through either `RegisterInfo` or register-kind/number pairs.

## Dependencies
The header depends on `Address`, `Opcode`, `ArchSpec`, `PluginInterface`, `RegisterInfo`, `RegisterValue`, `Target`, `UnwindPlan`, LLDB enums/types, and `llvm::Expected/Error`.

## Integration Points
Disassembly can call instruction emulation; unwind code uses emulation contexts for CFI; single-step implementations use breakpoint predictors. Plugins are registered through `PluginManager`.

## Risks
Not every architecture or instruction is guaranteed to be emulated. The default single-step predictor only supports selected architectures unless a subclass supplies a creator. Callback implementers must honor context semantics without assuming callbacks always represent real target mutation.

## Test/Build Signals
Tests should exercise plugin lookup, callback dispatch, context info setters/dumping, PC read/write helpers, unsupported architecture predictor behavior, and instruction-condition handling.
