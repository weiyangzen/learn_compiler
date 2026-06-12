# Research: sources/llvm-project/libc/include/llvm-libc-types/EFI_RUNTIME_SERVICES.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-types/EFI_RUNTIME_SERVICES.h` defines UEFI type declarations for UEFI ABI type and service-table declarations.

## Important APIs and Data Structures

Important declarations include `EFI_RESET_TYPE`, `EFI_VARIABLE_AUTHENTICATION_3_CERT_ID`, `EFI_RUNTIME_SERVICES`. Fields or enum constants visible in the file include `Type`, `IdSize`, `Hdr`, `GetTime`, `SetTime`, `GetWakeupTime`, `SetWakeupTime`, `SetVirtualAddressMap`, `ConvertPointer`, `GetVariable`, `GetNextVariableName`, `SetVariable`, `GetNextHighMonotonicCount`, `ResetSystem`, `UpdateCapsule`, `QueryCapsuleCapabilities`, `QueryVariableInfo`, `EfiResetCold`, `EfiResetWarm`, `EfiResetShutdown`, `EfiResetPlatformSpecific`, `EFI_RUNTIME_SERVICES_SIGNATURE`, and 10 more.

## Control Flow

Firmware supplies an `EFI_RUNTIME_SERVICES` table that remains callable according to UEFI runtime rules after boot services are exited.

## Dependencies

Direct includes are `../llvm-libc-macros/EFIAPI-macros.h`, `../llvm-libc-macros/stdint-macros.h`, `EFI_CAPSULE.h`, `EFI_MEMORY_DESCRIPTOR.h`, `EFI_PHYSICAL_ADDRESS.h`, `EFI_STATUS.h`, `EFI_TABLE_HEADER.h`, `EFI_TIME.h`, `char16_t.h`, `size_t.h`. The companion type CMake registry must list the same dependencies so generated include targets build in a stable order.

## Integration Points

Generated public headers include this type header through HdrGen specs or CMake target dependencies. Other libc type headers layer on it for compound ABI structures such as socket, ELF, dynamic-linker, and UEFI service definitions.

## Risks

These declarations describe public ABI layouts, so integer widths, field order, padding, calling conventions, and enum values must remain compatible with the external specification they model.

## Test/Build Signals

Build signals are successful standalone inclusion and successful compilation of headers that depend on this type target. Test signals include sizeof/offsetof/static-assert checks where applicable and integration tests that pass the type through public libc APIs.
