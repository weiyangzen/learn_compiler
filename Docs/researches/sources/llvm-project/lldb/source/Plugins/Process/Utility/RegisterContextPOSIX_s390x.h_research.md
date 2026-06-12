# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_s390x.h

## Purpose
Declares the shared POSIX s390x register context base.

## Important APIs/data structures
The class defines a local `RegInfo` summary, owns a `RegisterInfoInterface`, declares metadata APIs, set availability, register-table lookup, GPR/FPR classification, and pure virtual GPR/FPR read/write hooks.

## Control flow
The implementation fills `RegInfo` from s390x enum constants and delegates table lookup to the platform metadata provider.

## Dependencies
Depends on `RegisterContext_s390x.h`, `RegisterInfoInterface`, s390x register enums, LLDB `RegisterContext`, and logging declarations.

## Integration points
Used by POSIX s390x process plugins.

## Risks
Subclasses must implement the pure virtual register I/O methods. `RegInfo` must be initialized before metadata helpers are used.

## Test/build signals
Build signals are successful subclassing and enum consistency.
