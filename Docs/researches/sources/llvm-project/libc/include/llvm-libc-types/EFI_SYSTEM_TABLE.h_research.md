# Research: sources/llvm-project/libc/include/llvm-libc-types/EFI_SYSTEM_TABLE.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-types/EFI_SYSTEM_TABLE.h` defines UEFI type declarations for UEFI ABI type and service-table declarations.

## Important APIs and Data Structures

Important declarations include `EFI_SYSTEM_TABLE`. Fields or enum constants visible in the file include `Hdr`, `FirmwareRevision`, `ConsoleInHandle`, `ConsoleOutHandle`, `StandardErrorHandle`, `NumberOfTableEntries`, `EFI_SYSTEM_TABLE_SIGNATURE`, `EFI_2_100_SYSTEM_TABLE_REVISION`, `EFI_2_90_SYSTEM_TABLE_REVISION`, `EFI_2_80_SYSTEM_TABLE_REVISION`, `EFI_2_70_SYSTEM_TABLE_REVISION`, `EFI_2_60_SYSTEM_TABLE_REVISION`, `EFI_2_50_SYSTEM_TABLE_REVISION`, `EFI_2_40_SYSTEM_TABLE_REVISION`, `EFI_2_31_SYSTEM_TABLE_REVISION`, `EFI_2_30_SYSTEM_TABLE_REVISION`, `EFI_2_20_SYSTEM_TABLE_REVISION`, `EFI_2_10_SYSTEM_TABLE_REVISION`, `EFI_2_00_SYSTEM_TABLE_REVISION`, `EFI_1_10_SYSTEM_TABLE_REVISION`, `EFI_1_02_SYSTEM_TABLE_REVISION`, `EFI_SPECIFICATION_VERSION`, and 1 more.

## Control Flow

UEFI entry code receives an `EFI_SYSTEM_TABLE`, reads console/configuration fields, and reaches boot/runtime service tables through its embedded pointers.

## Dependencies

Direct includes are `../llvm-libc-macros/stdint-macros.h`, `EFI_BOOT_SERVICES.h`, `EFI_CONFIGURATION_TABLE.h`, `EFI_HANDLE.h`, `EFI_RUNTIME_SERVICES.h`, `EFI_SIMPLE_TEXT_INPUT_PROTOCOL.h`, `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL.h`, `EFI_STATUS.h`, `EFI_TABLE_HEADER.h`, `char16_t.h`, `size_t.h`. The companion type CMake registry must list the same dependencies so generated include targets build in a stable order.

## Integration Points

Generated public headers include this type header through HdrGen specs or CMake target dependencies. Other libc type headers layer on it for compound ABI structures such as socket, ELF, dynamic-linker, and UEFI service definitions.

## Risks

These declarations describe public ABI layouts, so integer widths, field order, padding, calling conventions, and enum values must remain compatible with the external specification they model.

## Test/Build Signals

Build signals are successful standalone inclusion and successful compilation of headers that depend on this type target. Test signals include sizeof/offsetof/static-assert checks where applicable and integration tests that pass the type through public libc APIs.
