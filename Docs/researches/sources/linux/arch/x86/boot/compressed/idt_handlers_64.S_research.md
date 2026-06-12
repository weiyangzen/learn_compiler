# Research: sources/linux/arch/x86/boot/compressed/idt_handlers_64.S

## Purpose
This file defines the assembly entry stubs for the decompressor’s early exception handlers on 64-bit x86.

## Important APIs/Data Structures
- Macro: `EXCEPTION_HANDLER name function error_code=0`.
- Exported handler entry points: `boot_page_fault`, `boot_nmi_trap`, and, when enabled, `boot_stage1_vc` and `boot_stage2_vc`.
- The macro constructs a `pt_regs`-compatible stack frame before calling the C handler.

## Control Flow
- Each generated handler optionally pushes a synthetic zero error code.
- It saves general-purpose registers in a fixed order, passes `%rsp` as `pt_regs *` in `%rdi`, passes the error code as the second argument in `%rsi`, and calls the designated C handler.
- It then restores registers, removes the error-code slot, and returns with `iretq`.

## Dependencies
- Depends on `<asm/segment.h>` and `../../entry/calling.h` for `ORIG_RAX` layout knowledge.
- C handlers live in `ident_map_64.c` and encrypted-guest code.

## Integration Points
- `idt_64.c` installs these stubs into the boot IDT.
- The C-side page-fault/NMI/VC handlers rely on the exact `pt_regs` layout built here.

## Risks
- Register-save order and stack layout are ABI-sensitive; any mismatch with the expected `pt_regs` view will corrupt handler behavior.
- Because these are early-boot handlers, ordinary debugging support is limited when they fail.

## Test/Build Signals
- Build signal is successful assembly and linkage with the referenced C symbols.
- Runtime signals include correct fault recovery in the decompressor and stable `iretq` return behavior.
