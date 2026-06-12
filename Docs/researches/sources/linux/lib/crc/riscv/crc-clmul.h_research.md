# Research: sources/linux/lib/crc/riscv/crc-clmul.h

## Purpose
Declares the concrete RISC-V CLMUL CRC helper functions and exposes the constant sets needed by dispatch headers.

## Important APIs/Data Structures
- Declares `crc16_msb_clmul()`, `crc32_msb_clmul()`, `crc32_lsb_clmul()`, `crc64_msb_clmul()`, and `crc64_lsb_clmul()`.
- Includes `crc-clmul-consts.h`.
- Guards CRC64 declarations with `CONFIG_64BIT`.

## Control Flow
There is no runtime control flow in the header. It establishes function prototypes used by architecture dispatch headers, while implementation files instantiate the template with the correct width and bit order.

## Dependencies
Depends on `<linux/types.h>`, RISC-V CLMUL constants, and matching implementation objects selected by the CRC Makefile.

## Integration Points
Included by RISC-V CRC-T10DIF, CRC32, and CRC64 dispatch headers. It is the shared declaration boundary between generic CRC main files and RISC-V Zbc implementations.

## Risks
Prototype and implementation mismatches would break optimized builds. CRC64 availability must stay synchronized with `CONFIG_64BIT` and Makefile object selection.

## Test/Build Signals
Build signal is successful RISC-V optimized CRC linkage without missing CLMUL symbols. Runtime signal is KUnit success when dispatch headers call these helpers.
