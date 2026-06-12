# Research: sources/llvm-project/libc/include/llvm-libc-types/EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-types/EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL.h` defines UEFI type declarations for UEFI ABI type and service-table declarations.

## Important APIs and Data Structures

Important declarations include `SIMPLE_TEXT_OUTPUT_MODE`, `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL`, `Reset`. Fields or enum constants visible in the file include `_EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL`, `MaxMode`, `Mode`, `Attribute`, `CursorColumn`, `CursorRow`, `CursorVisible`, `Reset`, `OutputString`, `TestString`, `QueryMode`, `SetMode`, `SetAttribute`, `ClearScreen`, `SetCursorPosition`, `EnableCursor`, `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL_GUID`.

## Control Flow

The header contributes declarations only. Public headers include it when they need the named type, and compiled code relies on the typedef/struct/enum layout without local runtime behavior.

## Dependencies

Direct includes are `../llvm-libc-macros/EFIAPI-macros.h`, `../llvm-libc-macros/stdint-macros.h`, `EFI_STATUS.h`, `size_t.h`. The companion type CMake registry must list the same dependencies so generated include targets build in a stable order.

## Integration Points

Generated public headers include this type header through HdrGen specs or CMake target dependencies. Other libc type headers layer on it for compound ABI structures such as socket, ELF, dynamic-linker, and UEFI service definitions.

## Risks

These declarations describe public ABI layouts, so integer widths, field order, padding, calling conventions, and enum values must remain compatible with the external specification they model.

## Test/Build Signals

Build signals are successful standalone inclusion and successful compilation of headers that depend on this type target. Test signals include sizeof/offsetof/static-assert checks where applicable and integration tests that pass the type through public libc APIs.
