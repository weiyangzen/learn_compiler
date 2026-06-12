# Research: sources/linux/arch/arm/include/asm/hwcap.h

## Purpose
Instruction set this cpu supports.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASMARM_HWCAP_H`, `ELF_HWCAP`, `ELF_HWCAP2`.
- Extern symbols referenced or declared here include `elf_hwcap2`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- Direct includes are `uapi/asm/hwcap.h`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `elf_hwcap2`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASMARM_HWCAP_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
