# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextFreeBSD_i386.h

## Purpose
Declares the FreeBSD i386 `RegisterInfoInterface` implementation.

## Important APIs/data structures
The class exposes a constructor taking `ArchSpec` and overrides `GetGPRSize`, `GetRegisterInfo`, and `GetRegisterCount`.

## Control flow
The header has no runtime control flow; it defines the metadata-provider contract implemented in the `.cpp` file.

## Dependencies
Depends only on `RegisterInfoInterface.h` from this utility area.

## Integration points
Used by POSIX x86 register contexts and by FreeBSD x86_64 compatibility metadata generation.

## Risks
Any API drift in `RegisterInfoInterface` requires updates here. The header intentionally exposes metadata only, not live register read/write.

## Test/build signals
Build signals are successful override compilation and inclusion from FreeBSD x86 process support.
