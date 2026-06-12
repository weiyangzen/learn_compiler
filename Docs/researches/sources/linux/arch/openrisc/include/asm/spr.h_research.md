# Research: sources/linux/arch/openrisc/include/asm/spr.h

## Purpose
Low-level accessors for OpenRISC special-purpose registers (SPRs), providing the inline assembly bridge used throughout the architecture code to read and write core hardware state.

## Important APIs/Data Structures
- functions: `mfspr`, `mfspr_off`
- macros/constants: `__ASM_OPENRISC_SPR_H`, `mtspr`, `mtspr_off`

## Control Flow
The header mostly establishes compile-time contracts first, then exposes inline helpers and declarations such as mfspr, mfspr_off for later C or assembly users.

## Dependencies
- Dependencies are primarily the architecture headers and generic kernel declarations that include this contract.

## Integration Points
- Consumed by neighboring architecture code through entry points such as `mfspr`, `mfspr_off`.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
