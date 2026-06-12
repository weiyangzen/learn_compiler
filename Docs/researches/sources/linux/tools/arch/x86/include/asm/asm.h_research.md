# Research: sources/linux/tools/arch/x86/include/asm/asm.h

## Purpose
This x86 tools header provides assembly-string and register-name abstraction macros for code shared between 32-bit and 64-bit x86, plus exception table helpers under `__KERNEL__`.

## Important APIs/Data Structures
- `__ASM_FORM*` macros emit either raw assembler tokens or C inline-assembly strings depending on `__ASSEMBLER__`.
- `__ASM_SEL()` and `__ASM_SEL_RAW()` select 32-bit or 64-bit forms based on `__x86_64__`.
- `_ASM_PTR`, `_ASM_ALIGN`, `_ASM_MOV`, `_ASM_INC`, `_ASM_DEC`, `_ASM_ADD`, `_ASM_SUB`, `_ASM_XADD`, and `_ASM_MUL` abstract size-specific assembly.
- `_ASM_AX` through `_ASM_DI` and `_ASM_ARG*` macros name registers for each ABI.
- Under `__KERNEL__`, `_ASM_EXTABLE*` macros emit exception-table entries, `_ASM_NOKPROBE` emits kprobe blacklist entries, and `ASM_CALL_CONSTRAINT` constrains inline asm with calls through `current_stack_pointer`.

## Control Flow
There is no runtime function. Preprocessor branches select assembler versus C string forms, 32-bit versus 64-bit registers, and kernel-only exception metadata support.

## Dependencies
Non-assembler mode includes `<linux/stringify.h>`. Kernel-only call constraints rely on compiler support for a global register variable tied to `_ASM_SP`.

## Integration Points
Atomic operations, cmpxchg helpers, low-level x86 tools assembly, and kernel-style inline asm fragments include this file to avoid duplicating ABI-specific register spellings.

## Risks
Register and argument macros encode ABI assumptions. Incorrect selection under x32 or 32-bit builds can generate invalid assembly. Exception table macros are section-format sensitive and must match objtool/kernel expectations.

## Test/Build Signals
Successful x86 32-bit and 64-bit tools builds using inline assembly are expected. Objtool or assembler diagnostics around exception tables or call frame setup are important failure signals.
