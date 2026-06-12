# Research: sources/linux/arch/x86/kernel/asm-offsets_32.c

## Purpose
This file contributes 32-bit-specific structure offsets and constants to the x86 asm-offset generation process. It supplements `asm-offsets.c` with the exact 32-bit `pt_regs`, saved context, TSS entry-stack, and EFI runtime offsets required by 32-bit assembly code.

## Important APIs/Data Structures
- `foo()`: dummy function used purely to emit `OFFSET()`/`DEFINE()` entries.
- Emits 32-bit `pt_regs` offsets such as `PT_EBX`, `PT_EIP`, `PT_CS`, `PT_OLDESP`, and `PT_OLDSS`.
- Emits `saved_context_gdt_desc` offset for resume/save state code.
- Defines `TSS_entry2task_stack`, the delta from entry stack to task stack pointer in the per-CPU TSS area.
- Defines `EFI_svam`, the offset of `set_virtual_address_map` inside `efi_runtime_services_t`.

## Control Flow
The file is included by `asm-offsets.c` only in 32-bit builds. During the offset-generation build pass, `foo()` emits one constant record per required field/derived expression. The preprocessor guard intentionally prevents direct standalone compilation.

## Dependencies
- `<linux/efi.h>` and `<asm/ucontext.h>` for the referenced structure layouts.
- Kernel kbuild offset macros supplied by the including `asm-offsets.c`.

## Integration Points
- Used by 32-bit entry/interrupt assembly, suspend/restore code, TSS-based stack switching, and EFI runtime glue.
- Relies on `asm-offsets.c` as the actual build entry point.

## Risks
- This file encodes assumptions about the exact relationship between `cpu_entry_area`, TSS fields, and entry-stack layout. Drift in those structures would break low-level stack switching if offsets were wrong.
- Because the generator is build-time only, failures show up later in assembly behavior rather than in direct tests.

## Test/Build Signals
- Must compile only through `asm-offsets.c`; direct compilation triggers a preprocessor error by design.
- Successful 32-bit x86 build and correct boot/entry behavior are the practical validation signals.
