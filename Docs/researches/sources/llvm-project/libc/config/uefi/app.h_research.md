# Research: sources/llvm-project/libc/config/uefi/app.h

## Purpose
Defines UEFI application properties shared with LLVM libc code running in UEFI environments.

## Important APIs/data structures
`AppProperties` stores `EFI_SYSTEM_TABLE *system_table` and `EFI_HANDLE image_handle`. A weak external `app` object exposes the properties in the LLVM libc namespace.

## Control flow
The header only declares data; startup or platform code must define/populate the weak `app` instance.

## Dependencies
Depends on EFI type headers, `hdr/stdint_proxy.h`, and LLVM libc config/architecture macros.

## Integration points
Used by UEFI-specific libc startup and runtime code needing the firmware system table or image handle.

## Risks
If `app` is not populated before libc code uses it, firmware calls can dereference invalid pointers. The weak declaration requires a matching definition in platform startup.

## Test/build signals
UEFI target builds and startup tests that access the system table/image handle validate integration.
