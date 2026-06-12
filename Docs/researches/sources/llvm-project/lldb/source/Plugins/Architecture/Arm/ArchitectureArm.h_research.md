# Research: sources/llvm-project/lldb/source/Plugins/Architecture/Arm/ArchitectureArm.h

## Purpose
Declares the Arm architecture plugin interface for LLDB.

## Important APIs and Data Structures
`ArchitectureArm` derives from `Architecture`. It declares plugin naming/registration, `OverrideStopInfo`, callable/opcode load-address conversion, `GetArchitectureUnwindPlan`, and `IsValidTrapInstruction`. The factory and constructor are private.

## Control flow
The implementation's factory creates the plugin for Arm triples. Once selected, LLDB routes Arm-specific stop handling, breakpoint address normalization, architecture-provided unwind plans, and trap validation through these overrides.

## Dependencies
Includes `lldb/Core/Architecture.h` and `lldb/Target/Thread.h`. Method signatures also depend on `AddressClass`, `RegisterContextUnwind`, `UnwindPlan`, `Target`, and LLVM byte arrays.

## Integration points
This header is consumed by `ArchitectureArm.cpp` and by LLDB's plugin registration system. It provides the Arm-specific hooks used by target, breakpoint, stepping, and unwinding subsystems.

## Risks
Because the class overrides core target behavior, address-bit mistakes can affect breakpoints and calls across ARM/Thumb modes. Unwind-plan override behavior must remain compatible with generic unwind plans passed into it.

## Test/Build Signals
Compilation confirms interface conformance. Functional signals include plugin selection for Arm targets, correct Thumb address handling, and Arm-specific unwind plans being requested when applicable.
