# Research: sources/linux/arch/arm/include/asm/opcodes-sec.h

## Purpose
Defines instruction encoding macros for ARM opcodes sec, letting low-level code emit architecture-specific opcodes in a portable header form.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_OPCODES_SEC_H`, `__SMC`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- Direct includes are `asm/opcodes.h`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_ARM_OPCODES_SEC_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
