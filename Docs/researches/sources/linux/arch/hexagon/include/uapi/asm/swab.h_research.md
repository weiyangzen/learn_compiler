# Research: sources/linux/arch/hexagon/include/uapi/asm/swab.h

## Purpose
This UAPI header advertises how Hexagon handles 64-bit byte swapping through 32-bit operations. It is a small architecture capability declaration rather than a provider of swap routines.

## Important APIs/Data Structures
The only meaningful symbol is `__SWAB_64_THRU_32__`, which tells generic byte-order helpers that 64-bit swap support should be composed from 32-bit operations. There are no structs, functions, or inline helpers here.

## Control Flow
There is no runtime control flow. The effect is entirely at preprocessing and generic-header selection time.

## Dependencies
The file is intentionally standalone and exports only its capability macro under the `_ASM_SWAB_H` include guard. Downstream byte-order code interprets the macro.

## Integration Points
This header integrates with generic Linux swab and byteorder infrastructure wherever `asm/swab.h` is included for architecture capability checks. Its presence influences which generic inline implementations become visible to consumers.

## Risks
Because the file is so small, the main risk is an incorrect capability declaration that silently selects suboptimal or wrong generic swap paths. Removing or renaming the macro could cause compile failures or different code generation in callers.

## Test/Build Signals
Signals are indirect and compile-oriented: successful inclusion through generic byteorder paths shows the header is wired correctly. Functional issues would appear only when callers exercise 64-bit swab operations on Hexagon.
