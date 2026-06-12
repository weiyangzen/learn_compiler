# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_arm.h

## Purpose
Declares the shared POSIX ARM register context base class.

## Important APIs/data structures
The class derives from `RegisterContext`, owns `std::unique_ptr<RegisterInfoPOSIX_arm>`, declares metadata query APIs, GPR/FPR classification helpers, `GetFPUSize`, and pure virtual GPR/FPR read/write hooks.

## Control flow
The declaration establishes a template-method pattern: common code handles register metadata while OS-specific subclasses handle live register transfer.

## Dependencies
Depends on `RegisterInfoInterface`, `RegisterInfoPOSIX_arm`, LLDB `RegisterContext`, and logging declarations.

## Integration points
Used by POSIX ARM process plugins as the common architecture layer.

## Risks
Subclasses must implement all pure virtual read/write methods. The metadata object must outlive all query calls via the owned pointer.

## Test/build signals
Build signals are successful subclass implementations and override compatibility with `RegisterContext`.
