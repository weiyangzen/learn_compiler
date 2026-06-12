# Research: sources/linux/arch/loongarch/include/asm/asm-extable.h

## Purpose
This header defines the LoongArch exception-table encoding macros used by assembly and inline assembly. It is the architecture contract for annotating faulting instructions with fixup targets and typed recovery metadata.

## Important APIs/Data Structures
Key constants are `EX_TYPE_NONE`, `EX_TYPE_FIXUP`, `EX_TYPE_UACCESS_ERR_ZERO`, and `EX_TYPE_BPF`. Important macros include `__ASM_EXTABLE_RAW`, `_ASM_EXTABLE`, `EX_DATA_REG_ERR`, `EX_DATA_REG_ZERO`, `EX_DATA_REG(reg, gpr)`, `_ASM_EXTABLE_UACCESS_ERR_ZERO`, and `_ASM_EXTABLE_UACCESS_ERR`.

## Control Flow
The header itself does not execute code, but it encodes the data that drives exception recovery control flow at runtime. Callers attach fixup entries to fault-prone instructions, and the kernel’s exception-table walker later uses the type and data fields to decide how to recover and which registers to update.

## Dependencies
The assembler side depends on section and relocation support, while the C-inline side depends on `<linux/bits.h>`, `<linux/stringify.h>`, and `<asm/gpr-num.h>`. The runtime exception-table handler elsewhere in the architecture must interpret the encoded types consistently.

## Integration Points
User-access routines, BPF helpers, and other fault-recoverable low-level assembly code use these macros to annotate instructions. In the listed subset, the Hexagon-style user-copy logic has an analogous concern, but on LoongArch this header defines the formal exception-table format.

## Risks
Bad exception-table metadata can turn recoverable faults into crashes or silently corrupt error reporting registers. Because the header supports both assembler and inline-assembly use, consistency across both forms is important.

## Test/Build Signals
Compile and assembly success of callers are the first signals. Runtime validation requires fault-injection or user-access tests that confirm fixup handlers set the correct error and zeroed registers.
