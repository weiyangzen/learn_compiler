# Research: sources/llvm-project/libc/include/llvm-libc-types/EFI_STATUS.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-types/EFI_STATUS.h` defines UEFI type declarations for UEFI ABI type and service-table declarations.

## Important APIs and Data Structures

Important declarations include `EFI_STATUS`. Fields or enum constants visible in the file include `EFI_STATUS`, `EFI_SUCCESS`, `EFI_LOAD_ERROR`, `EFI_INVALID_PARAMETER`, `EFI_UNSUPPORTED`, `EFI_BAD_BUFFER_SIZE`, `EFI_BUFFER_TOO_SMALL`, `EFI_NOT_READY`, `EFI_DEVICE_ERROR`, `EFI_WRITE_PROTECTED`, `EFI_OUT_OF_RESOURCES`, `EFI_VOLUME_CORRUPTED`, `EFI_VOLUME_FULL`, `EFI_NO_MEDIA`, `EFI_MEDIA_CHANGED`, `EFI_NOT_FOUND`, `EFI_ACCESS_DENIED`, `EFI_NO_RESPONSE`, `EFI_NO_MAPPING`, `EFI_TIMEOUT`, `EFI_NOT_STARTED`, `EFI_ALREADY_STARTED`, and 20 more.

## Control Flow

The header contributes declarations only. Public headers include it when they need the named type, and compiled code relies on the typedef/struct/enum layout without local runtime behavior.

## Dependencies

Direct includes are `../llvm-libc-macros/stdint-macros.h`. The companion type CMake registry must list the same dependencies so generated include targets build in a stable order.

## Integration Points

Generated public headers include this type header through HdrGen specs or CMake target dependencies. Other libc type headers layer on it for compound ABI structures such as socket, ELF, dynamic-linker, and UEFI service definitions.

## Risks

These declarations describe public ABI layouts, so integer widths, field order, padding, calling conventions, and enum values must remain compatible with the external specification they model.

## Test/Build Signals

Build signals are successful standalone inclusion and successful compilation of headers that depend on this type target. Test signals include sizeof/offsetof/static-assert checks where applicable and integration tests that pass the type through public libc APIs.
