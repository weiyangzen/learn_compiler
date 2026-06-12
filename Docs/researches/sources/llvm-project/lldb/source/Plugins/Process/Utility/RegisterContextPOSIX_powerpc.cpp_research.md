# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_powerpc.cpp

## Purpose
Implements the shared POSIX PowerPC register context metadata layer for GPR, FPR, and VMX registers.

## Important APIs/data structures
Defines register-number arrays for GPR, FPR, and VMX sets, `g_reg_sets_powerpc`, classification helpers `IsGPR`, `IsFPR`, `IsVMX`, metadata query methods, and `IsRegisterSetAvailable`.

## Control flow
Construction owns a supplied `RegisterInfoInterface`. Register counts and sets are based on PowerPC enum ranges. Metadata is delegated to the platform-specific register-info provider. Register-set count iterates over the fixed three sets and includes all sets currently marked available.

## Dependencies
Depends on the paired header, `RegisterContext_powerpc.h`, `RegisterInfoInterface`, and LLDB register utility headers.

## Integration points
Used by POSIX PowerPC OS/process subclasses that implement `ReadGPR`, `ReadFPR`, `ReadVMX`, and matching writes while sharing register-set metadata.

## Risks
The implementation assumes GPR register numbers start at zero and validates that with `static_assert`. VMX is always considered available by the base; subclasses must make actual I/O match the advertised set.

## Test/build signals
Build signals include enum-range consistency and successful platform provider ownership. Runtime signals include correct PowerPC register-set display and VMX read/write behavior.
