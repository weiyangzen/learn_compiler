# Research: sources/llvm-project/libc/include/llvm-libc-types/EFI_MEMORY_DESCRIPTOR.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-types/EFI_MEMORY_DESCRIPTOR.h` defines UEFI type declarations for UEFI ABI type and service-table declarations.

## Important APIs and Data Structures

Important declarations include `EFI_MEMORY_DESCRIPTOR`. Fields or enum constants visible in the file include `Type`, `PhysicalStart`, `VirtualStart`, `NumberOfPages`, `Attribute`, `EFI_MEMORY_DESCRIPTOR_VERSION`, `EFI_MEMORY_UC`, `EFI_MEMORY_WC`, `EFI_MEMORY_WT`, `EFI_MEMORY_WB`, `EFI_MEMORY_UCE`, `EFI_MEMORY_WP`, `EFI_MEMORY_RP`, `EFI_MEMORY_XP`, `EFI_MEMORY_NV`, `EFI_MEMORY_MORE_RELIABLE`, `EFI_MEMORY_RO`, `EFI_MEMORY_SP`, `EFI_MEMORY_CPU_CRYPTO`, `EFI_MEMORY_RUNTIME`, `EFI_MEMORY_ISA_VALID`, `EFI_MEMORY_ISA_MASK`.

## Control Flow

The header contributes declarations only. Public headers include it when they need the named type, and compiled code relies on the typedef/struct/enum layout without local runtime behavior.

## Dependencies

Direct includes are `../llvm-libc-macros/stdint-macros.h`, `EFI_PHYSICAL_ADDRESS.h`, `EFI_VIRTUAL_ADDRESS.h`. The companion type CMake registry must list the same dependencies so generated include targets build in a stable order.

## Integration Points

Generated public headers include this type header through HdrGen specs or CMake target dependencies. Other libc type headers layer on it for compound ABI structures such as socket, ELF, dynamic-linker, and UEFI service definitions.

## Risks

These declarations describe public ABI layouts, so integer widths, field order, padding, calling conventions, and enum values must remain compatible with the external specification they model.

## Test/Build Signals

Build signals are successful standalone inclusion and successful compilation of headers that depend on this type target. Test signals include sizeof/offsetof/static-assert checks where applicable and integration tests that pass the type through public libc APIs.
