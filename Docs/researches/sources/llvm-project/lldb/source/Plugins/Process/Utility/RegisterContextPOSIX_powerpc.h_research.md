# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_powerpc.h

## Purpose
Declares the shared POSIX PowerPC register context base and the internal PowerPC LLDB register-number enum.

## Important APIs/data structures
The enum defines GPR, FPR, and VMX register ranges plus counts. The class stores cached arrays for GPR/FPR/VMX values, owns a `RegisterInfoInterface`, declares metadata APIs, set availability, classification helpers, and pure virtual read/write hooks for all three sets.

## Control flow
The header establishes the register numbering used by the implementation arrays and by concrete subclasses.

## Dependencies
Depends on `RegisterContext_powerpc.h`, `RegisterInfoInterface`, LLDB `RegisterContext`, and logging declarations.

## Integration points
Used by POSIX PowerPC process plugins and FreeBSD PowerPC metadata providers in the listed set.

## Risks
Enum ordering is part of the ABI inside this utility layer; changing it requires updates to metadata tables and classification logic. Subclasses must implement VMX access if the base advertises VMX.

## Test/build signals
Build signals include enum references compiling in register-info fragments and concrete subclasses satisfying the pure virtual hooks.
