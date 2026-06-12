# Research: sources/linux/arch/arm/include/asm/kexec-internal.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for kexec internal.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- Important data structures include structs `kexec_relocate_data`.
- Notable macros or constants include `_ARM_KEXEC_INTERNAL_H`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `kexec_relocate_data`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `_ARM_KEXEC_INTERNAL_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
