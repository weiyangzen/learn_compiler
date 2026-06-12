# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoAndSetInterface.h

## Purpose
This header extends `RegisterInfoInterface` for architectures that group registers into named register sets. It adds the floating-point register size and APIs for enumerating register sets and mapping individual register numbers back to a set.

## Important APIs/data structures
`RegisterInfoAndSetInterface` inherits `RegisterInfoInterface`. It requires `GetFPRSize()`, `GetRegisterSet(size_t)`, `GetRegisterSetCount()`, and `GetRegisterSetFromRegisterIndex(uint32_t)`. Returned sets are `lldb_private::RegisterSet` objects with names, short names, counts, and register-number arrays.

## Control flow
The class has no implementation logic beyond forwarding construction to the base class. Control flow is entirely virtual: concrete architecture classes provide static or dynamic register-set tables and answer queries through this contract.

## Dependencies
It includes `RegisterInfoInterface.h`, `lldb/Utility/ArchSpec.h`, and LLDB private type definitions. Concrete implementations rely on `lldb/Target/RegisterContext.h` for `RegisterSet`.

## Integration points
POSIX ARM, ARM64, LoongArch64, and RISC-V register-info classes use this interface because their process backends need GPR/FPR sizing plus set organization for UI, protocol, and native-register operations.

## Risks
The interface assumes stable pointers from `GetRegisterSet()`. Implementations backed by vectors must not invalidate the data after returning it. `GetRegisterSetFromRegisterIndex()` must use the same numbering space as `RegisterInfo::kinds[eRegisterKindLLDB]`; otherwise set-based reads and displays can be wrong.

## Test/build signals
Compile signals come from every derived class implementing all pure virtual methods. Runtime tests should validate that each register appears in the expected set, out-of-range set requests return null, and FPR/GPR sizes match native context buffers.
