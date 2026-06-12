# Research: sources/linux/arch/m68k/68000/ints.h

## Purpose
Provides the minimal shared declaration for the 68000 interrupt dispatcher implemented in `ints.c` and invoked from assembler entry code.

## Important APIs/Data Structures
Forward-declares `struct pt_regs` and declares `asmlinkage void process_int(int vec, struct pt_regs *fp);`.

## Control Flow
There is no runtime logic. The header exists so assembler-adjacent C code can type the interrupt dispatcher consistently without pulling in heavier register definitions.

## Dependencies
Depends only on `<linux/linkage.h>` and the forward declaration of `struct pt_regs`.

## Integration Points
Included by `ints.c`; conceptually bridges `entry.S` interrupt stubs to the C IRQ walker. It keeps the interface visible without exposing the full implementation.

## Risks
The interface is tiny, so the main risk is drift between the declaration and the actual calling convention used by assembler code. Because this file does not include full register definitions, callers must ensure the forward declaration remains sufficient.

## Test/Build Signals
Participates indirectly when `ints.c` compiles. There are no tests; failure mode is compile-time mismatch or runtime ABI breakage between C and assembly.
