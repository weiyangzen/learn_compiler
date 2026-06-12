# Research: sources/linux/arch/arm64/include/asm/asm-extable.h

## Purpose
This header defines the arm64 assembly and inline-assembly helpers for emitting exception-table entries. It describes the exception record format, supported fixup types, and convenience macros for user-access and unaligned-load fault handling.

## Important APIs/Data Structures
- Exception types include `EX_TYPE_NONE`, `EX_TYPE_BPF`, `EX_TYPE_UACCESS_ERR_ZERO`, `EX_TYPE_KACCESS_ERR_ZERO`, `EX_TYPE_UACCESS_CPY`, and `EX_TYPE_LOAD_UNALIGNED_ZEROPAD`.
- Data-field encodings are defined by `EX_DATA_REG_*`, `EX_DATA_UACCESS_WRITE`, and the `EX_DATA_REG` helper.
- Both assembler and C-string forms of `__ASM_EXTABLE_RAW` are provided.
- Convenience macros include `_ASM_EXTABLE_UACCESS`, `_ASM_EXTABLE_UACCESS_ERR`, `_ASM_EXTABLE_KACCESS`, and `_ASM_EXTABLE_LOAD_UNALIGNED_ZEROPAD`.

## Control Flow
- The header does not execute code directly; it emits `__ex_table` records that tell the arm64 fault handler how to recover from a faulting instruction.
- Assembler-only helper macros `_asm_extable_uaccess` and `_asm_extable_uaccess_cpy` are used by higher-level user-access helpers.
- In C inline assembly mode, the macros stringify register numbers through `__DEFINE_ASM_GPR_NUMS`.

## Dependencies
- Includes `linux/bits.h` and `asm/gpr-num.h`, plus `linux/stringify.h` in C mode.
- Consumed by assembly code that performs faultable user or kernel accesses.

## Integration Points
- Used directly by `asm-uaccess.h` and indirectly by many low-level copy/get/put routines.
- Encodes arm64-specific fixup semantics that generic exception-table walkers must understand.

## Risks
- The compact `type` and `data` encoding is an ABI with exception fixup code; drift breaks fault recovery in hard-to-debug ways.
- Register-number encoding assumes the helper macros and the consuming fixup logic agree on field positions.
- Uaccess and zeropad paths are security-sensitive because they affect fault containment and copied data shape.

## Test/Build Signals
- Build validation comes from successful expansion in assembly and inline assembly users.
- Runtime validation occurs when faults are taken and recovered correctly during user access or unaligned load handling.
