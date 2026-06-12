# Research: sources/linux/arch/arm64/include/asm/device.h

## Purpose
Provides empty arm64-specific `dev_archdata` and `pdev_archdata` payloads so the generic device model can instantiate architecture hooks even when arm64 needs no extra fields.

## Important APIs/Data Structures
- Structs: `dev_archdata`, `pdev_archdata`.
- Important macros/constants: `__ASM_DEVICE_H`.

## Control Flow
There is no runtime flow; the structures are placeholders.

## Dependencies
- Direct header dependencies are minimal; most value is in local constants or declarations.

## Integration Points
Included by generic device structures that expect architecture-owned extension members to exist.

## Risks
Although empty today, this header participates in common structure layouts, so unnecessary edits can create cross-architecture merge friction.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
