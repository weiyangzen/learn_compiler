# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_x86.h

## Purpose
Declares the shared POSIX x86 register context base for i386 and x86_64.

## Important APIs/data structures
The class derives from `RegisterContext`, declares metadata APIs, `FPRType`, many static subregister containment/invalidation arrays, cached `FPR` and `YMM` state, owned platform `RegisterInfoInterface`, classification helpers, YMM/XSTATE conversion, and pure virtual GPR/FPR read/write hooks.

## Control flow
The implementation uses this contract to combine platform-specific register metadata with common x86 register-set and AVX behavior.

## Dependencies
Depends on `RegisterContext_x86.h`, `RegisterInfoInterface`, shared x86_64 register info, x86 register enums, LLDB `RegisterContext`, and logging.

## Integration points
Used by POSIX x86 process plugins and by Linux/BSD x86 metadata providers in this file set.

## Risks
The large static invalidation tables must stay synchronized with register enum ordering and metadata `value_regs`/`invalidate_regs`. Subclasses must implement all live GPR/FPR access.

## Test/build signals
Build signals are successful enum/table references and subclass implementations. Runtime signals include correct subregister invalidation and AVX/FPR set behavior.
