# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextWindows_x86_64.h

## Purpose
This header declares the Windows-specific x86_64 register-info provider. Despite the `RegisterContext` name, it is a `RegisterInfoInterface` implementation that supplies LLDB metadata for Windows x86_64 GPR and XMM registers.

## Important APIs/data structures
`RegisterContextWindows_x86_64` overrides `GetGPRSize()`, `GetRegisterInfo()`, `GetRegisterCount()`, and `GetUserRegisterCount()`. It does not add public state; all architecture data is supplied by the implementation file's static tables.

## Control flow
Construction stores the target architecture via the base class. Later calls simply return static metadata and sizes. There is no register read/write logic here.

## Dependencies
The header depends only on `RegisterInfoInterface.h`. The implementation supplies the x86 register-number dependencies.

## Integration points
Windows process plugins instantiate this class to map Windows native context storage to LLDB register names, generic roles, DWARF numbers, and LLDB register numbers.

## Risks
The class name can be confused with a full `RegisterContext`; it is metadata-only. Since `GetUserRegisterCount()` is overridden, future internal-only Windows registers would require careful separation from public register count.

## Test/build signals
Compile tests should verify that the class satisfies `RegisterInfoInterface`. Runtime validation should confirm that only x86_64 `ArchSpec` instances are accepted and that register counts match the static table in the `.cpp`.
