# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoInterface.h

## Purpose
This header defines the minimal abstract interface LLDB process utility code uses to describe an architecture's register table. It stores the target `ArchSpec` and exposes the common metadata needed by register contexts: GPR byte size, the contiguous `RegisterInfo` array, and register counts.

## Important APIs/data structures
`RegisterInfoInterface` is an abstract base class in `lldb_private`. Its required APIs are `GetGPRSize()`, `GetRegisterInfo()`, and `GetRegisterCount()`. `GetUserRegisterCount()` defaults to `GetRegisterCount()` but can be overridden by implementations that append LLDB-internal registers. `GetTargetArchitecture()` returns the constructor-supplied `ArchSpec`.

## Control flow
There is no runtime algorithm beyond construction and virtual dispatch. Subclasses bind architecture-specific tables during construction, then callers query the virtual methods through this stable interface.

## Dependencies
The file depends on `lldb/Utility/ArchSpec.h`, `lldb/lldb-private-types.h`, and standard `vector`. It references `RegisterInfo` from LLDB private types.

## Integration points
Architecture classes such as Windows x86_64, POSIX PowerPC, and POSIX register-info providers inherit this interface. Native and remote process plugins can consume a concrete instance without knowing the register-table source.

## Risks
Incorrect `GetRegisterCount()` or `GetUserRegisterCount()` implementations can expose internal registers as user-visible or hide real registers. The stored `ArchSpec` is copied, so subclasses should not expect later target-architecture mutation to be reflected.

## Test/build signals
Build coverage should compile every subclass against this pure interface. Runtime signals include register enumeration tests checking table size, generic register mapping, and the distinction between user-visible and internal register counts.
