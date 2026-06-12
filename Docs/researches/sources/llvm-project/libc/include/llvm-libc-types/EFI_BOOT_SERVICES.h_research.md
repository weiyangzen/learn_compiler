# Research: sources/llvm-project/libc/include/llvm-libc-types/EFI_BOOT_SERVICES.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-types/EFI_BOOT_SERVICES.h` defines UEFI type declarations for UEFI ABI type and service-table declarations.

## Important APIs and Data Structures

Important declarations include `EFI_BOOT_SERVICES`. Fields or enum constants visible in the file include `Hdr`, `RaiseTPL`, `RestoreTPL`, `AllocatePages`, `FreePages`, `GetMemoryMap`, `AllocatePool`, `FreePool`, `CreateEvent`, `SetTimer`, `WaitForEvent`, `SignalEvent`, `CloseEvent`, `CheckEvent`, `InstallProtocolInterface`, `ReinstallProtocolInterface`, `UninstallProtocolInterface`, `HandleProtocol`, `RegisterProtocolNotify`, `LocateHandle`, `LocateDevicePath`, `InstallConfigurationTable`, and 24 more.

## Control Flow

Firmware supplies an `EFI_BOOT_SERVICES` table; callers dereference the function pointers in fixed table order to allocate memory, manage events, locate/open protocols, start images, and exit boot services.

## Dependencies

Direct includes are `../llvm-libc-macros/EFIAPI-macros.h`, `EFI_ALLOCATE_TYPE.h`, `EFI_DEVICE_PATH_PROTOCOL.h`, `EFI_EVENT.h`, `EFI_GUID.h`, `EFI_INTERFACE_TYPE.h`, `EFI_LOCATE_SEARCH_TYPE.h`, `EFI_MEMORY_DESCRIPTOR.h`, `EFI_MEMORY_TYPE.h`, `EFI_OPEN_PROTOCOL_INFORMATION_ENTRY.h`, `EFI_PHYSICAL_ADDRESS.h`, `EFI_STATUS.h`, and 5 more. The companion type CMake registry must list the same dependencies so generated include targets build in a stable order.

## Integration Points

Generated public headers include this type header through HdrGen specs or CMake target dependencies. Other libc type headers layer on it for compound ABI structures such as socket, ELF, dynamic-linker, and UEFI service definitions.

## Risks

These declarations describe public ABI layouts, so integer widths, field order, padding, calling conventions, and enum values must remain compatible with the external specification they model.

## Test/Build Signals

Build signals are successful standalone inclusion and successful compilation of headers that depend on this type target. Test signals include sizeof/offsetof/static-assert checks where applicable and integration tests that pass the type through public libc APIs.
