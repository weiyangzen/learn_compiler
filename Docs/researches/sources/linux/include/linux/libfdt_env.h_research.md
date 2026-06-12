# Research: sources/linux/include/linux/libfdt_env.h

## Purpose
`libfdt_env.h` adapts libfdt to Linux kernel types and endian helpers. It defines fixed-width FDT cell types and conversion macros expected by the shared libfdt code.

## Important APIs/Data Structures
It maps `INT32_MAX` and `UINT32_MAX` to kernel `S32_MAX` and `U32_MAX`. It typedefs `fdt16_t`, `fdt32_t`, and `fdt64_t` as big-endian kernel integer types. Conversion macros map FDT endian operations to `be32_to_cpu`, `cpu_to_be32`, `be64_to_cpu`, and `cpu_to_be64`.

## Control Flow
There is no runtime control flow in the header. The macros are used by libfdt call paths whenever reading or writing big-endian FDT cells.

## Dependencies
It includes `linux/limits.h`, `linux/string.h`, and `asm/byteorder.h`.

## Integration Points
`linux/libfdt.h` includes this file before the shared libfdt declarations. Device-tree parsing and mutation code relies on these definitions to interpret flattened blobs correctly on all CPU endiannesses.

## Risks
Incorrect endian mappings would corrupt device-tree cell interpretation. The file defines `INT32_MAX`/`UINT32_MAX` names directly, so conflicts with other definitions must be avoided by include ordering and guards.

## Test/Build Signals
Build coverage comes from FDT users on little- and big-endian architectures. Runtime signals include correct property parsing, address/size cell interpretation, and blob generation/modification tests.
