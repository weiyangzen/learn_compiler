# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/RegisterContextKDP_arm.h

## Purpose
`RegisterContextKDP_arm.h` declares the KDP-backed ARM register context used for Darwin kernel debugging.

## Important APIs/data structures
`RegisterContextKDP_arm` derives from `RegisterContextDarwin_arm`, overrides register-set read/write hooks for GPR, FPU, EXC, and DBG sets, and stores a `ThreadKDP &m_kdp_thread`.

## Control flow
The Darwin base class drives high-level register access and calls these protected hooks when it needs to materialize or write a register set. This subclass supplies the KDP transport-specific implementation.

## Dependencies
The header depends on `Plugins/Process/Utility/RegisterContextDarwin_arm.h` and forward-declares `ThreadKDP`.

## Integration points
It is instantiated by `ThreadKDP` for ARM KDP sessions and works with `CommunicationKDP` through the `.cpp` implementation.

## Risks
The class is tightly coupled to Darwin ARM register layout and KDP flavor numbers. If the base-class hook signatures change, the plugin will fail to compile.

## Test/build signals
Build signals verify override compatibility. Runtime signals are correct ARM register reads, writes, and single-step behavior in a KDP session.
