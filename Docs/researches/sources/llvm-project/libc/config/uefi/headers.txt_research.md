# Research: sources/llvm-project/libc/config/uefi/headers.txt

## Purpose
Declares public headers for UEFI LLVM libc.

## Important APIs/data structures
`TARGET_PUBLIC_HEADERS` includes `libc.include.errno` and `libc.include.uefi`.

## Control flow
The file performs one unconditional CMake list assignment.

## Dependencies
Depends on errno and UEFI header targets.

## Integration points
Defines the include surface for UEFI applications using LLVM libc.

## Risks
The header surface is minimal and must remain aligned with the single errno entrypoint and UEFI app-property support.

## Test/build signals
Generated header builds and UEFI compile tests including `errno.h` and the UEFI header validate this file.
