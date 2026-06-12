# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/RegisterContextKDP_x86_64.h

## Purpose
`RegisterContextKDP_x86_64.h` declares the x86_64 KDP-backed Darwin register context.

## Important APIs/data structures
`RegisterContextKDP_x86_64` derives from `RegisterContextDarwin_x86_64`, overrides GPR/FPU/EXC read/write hooks, and stores `ThreadKDP &m_kdp_thread`.

## Control flow
The Darwin base class invokes these hooks as needed for register materialization and writes. The subclass supplies KDP transport behavior in its implementation file.

## Dependencies
The header depends on `RegisterContextDarwin_x86_64.h` and a forward declaration of `ThreadKDP`.

## Integration points
This class is selected by `ThreadKDP` for x86_64 KDP sessions and supports process resume/stepping through base-class register mechanisms.

## Risks
Signature or layout drift in the Darwin utility context would break this adapter. x86_64 debug-register support is not exposed here the way ARM DBG hooks are.

## Test/build signals
Build coverage validates the override set. Runtime signals include x86_64 register read/write support in kernel debugging sessions.
