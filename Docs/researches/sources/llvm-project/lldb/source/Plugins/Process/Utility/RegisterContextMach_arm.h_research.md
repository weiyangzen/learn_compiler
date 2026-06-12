# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextMach_arm.h

## Purpose
Declares the Mach-specific ARM register context subclass.

## Important APIs/data structures
The class derives from `RegisterContextDarwin_arm`, declares constructor/destructor, and overrides low-level GPR, FPU, exception, and debug read/write hooks.

## Control flow
The header only declares the hooks; the `.cpp` file maps them to Mach `thread_get_state` and `thread_set_state` calls.

## Dependencies
Depends on `RegisterContextDarwin_arm.h` for native structs, flavor word counts, and abstract hook declarations.

## Integration points
Used by Apple process plugins as the concrete Darwin ARM register context.

## Risks
It is only meaningful when the Darwin ARM base class layouts match Mach kernel state. Non-Apple builds rely on guards in the implementation.

## Test/build signals
Build signals are successful subclassing of `RegisterContextDarwin_arm` and Apple Mach header availability.
