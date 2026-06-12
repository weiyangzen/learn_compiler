# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_arm.cpp

## Purpose
Implements the shared POSIX ARM `RegisterContext` metadata layer. It delegates platform-specific register descriptions to `RegisterInfoPOSIX_arm` and leaves actual register I/O to subclasses.

## Important APIs/data structures
Important APIs include `IsGPR`, `IsFPR`, `GetRegisterOffset`, `GetRegisterSize`, `GetRegisterCount`, `GetGPRSize`, `GetRegisterInfoAtIndex`, `GetRegisterSetCount`, `GetRegisterSet`, and `GetRegisterName`.

## Control flow
Construction stores a `unique_ptr<RegisterInfoPOSIX_arm>`. Queries call through to that register-info object. `IsGPR` and `IsFPR` classify registers by asking the metadata object for the register set containing an index. Invalidation is currently a no-op.

## Dependencies
Depends on the paired header, `RegisterInfoPOSIX_arm`, and LLDB register/value utility headers included in this source.

## Integration points
Subclasses for concrete OS/process plugins inherit this class and implement `ReadGPR`, `ReadFPR`, `WriteGPR`, and `WriteFPR` while reusing the common metadata surface.

## Risks
The implementation assumes register indices passed to size/offset helpers are valid; invalid indices can index the metadata array. No caching invalidation is performed in the base.

## Test/build signals
Build signals include successful construction with `RegisterInfoPOSIX_arm`. Runtime signals include register-set enumeration and correct GPR/FPR classification in ARM POSIX process plugins.
