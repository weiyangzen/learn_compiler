# Research: sources/linux/arch/x86/include/asm/GEN-for-each-reg.h

## Purpose
This header is a small macro-expansion list that enumerates general-purpose registers in machine order for 64-bit and 32-bit x86 builds.

## Important APIs/Data Structures
- Each line expands `GEN(<reg>)` for either the 64-bit register set (`rax`..`r15`) or the 32-bit set (`eax`..`edi`).

## Control Flow
- A consumer defines `GEN` before including the file, then receives one expansion per register in the documented order.
- `CONFIG_64BIT` selects the register list shape.

## Dependencies
- Depends on the including file to define the `GEN` macro.

## Integration Points
- Intended for code generation patterns that need a canonical register iteration order.

## Risks
- The comment explicitly notes that ordering matters; reordering would break users that rely on architectural or ABI order.

## Test/Build Signals
- Build failures in consumers are the main signal if the macro contract changes.
