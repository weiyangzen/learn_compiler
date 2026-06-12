# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextDarwin_x86_64.h

## Purpose
Declares the abstract Darwin x86_64 register context and the native GPR, FPU, and exception state layouts used by the implementation.

## Important APIs/data structures
The class derives from `lldb_private::RegisterContext` and overrides register enumeration, set lookup, single and bulk register reads/writes, register-kind conversion, and hardware single stepping. It defines `GPR`, `MMSReg`, `XMMReg`, `FPU`, and `EXC`, plus flavor IDs, word counts, cached structs, and error caches.

## Control flow
Common logic in the `.cpp` file uses the pure virtual `DoReadGPR`, `DoReadFPU`, `DoReadEXC`, `DoWriteGPR`, `DoWriteFPU`, and `DoWriteEXC` hooks declared here. Helper functions track cached set validity and route native register numbers to state sets.

## Dependencies
Depends on `lldb/Target/RegisterContext.h` and LLDB private declarations. Concrete subclasses provide platform calls for the abstract hooks.

## Integration points
The header is the interface between Darwin architecture logic and Mach-specific implementations such as `RegisterContextMach_x86_64`.

## Risks
The native struct layout and flavor IDs are ABI-sensitive. Any field order change affects offsets in the register metadata table and thread-state transfer. The abstract hooks must be implemented for the class to be usable.

## Test/build signals
Compile signals come from override checking and concrete subclass implementation. Behavioral signals are register display, stepping, expression checkpointing, and exception-register reads on Darwin x86_64 targets.
