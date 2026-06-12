# Research: sources/linux/arch/mips/power/hibernate_asm.S

## Purpose
This assembly file provides the low-level MIPS hibernation suspend and resume routines. It saves callee-saved registers before invoking the generic snapshot code and later restores memory pages and register state when resuming from the saved image.

## Important APIs/data structures
- `swsusp_arch_suspend`: assembly entry that stores callee-saved registers into `saved_regs` and jumps to `swsusp_save`.
- `restore_image`: copies each saved page from the page-backup list back to its original address, restores saved registers, and returns.
- External/global data: `saved_regs` and `restore_pblist`.

## Control flow
During suspend, `swsusp_arch_suspend` writes `ra`, `sp`, `fp`, `gp`, and `s0-s7` into `saved_regs`, then jumps to `swsusp_save` in the generic hibernation core. During resume, `restore_image` walks the linked `restore_pblist`, copying one page at a time from the temporary buffer address to the original address using register-sized loads/stores. After all pages are restored, it reloads the saved callee-saved registers from `saved_regs`, sets `v0` to zero, and returns to the restored caller.

## Dependencies
- MIPS assembler support macros and structure offsets from `asm-offsets.h`.
- Generic suspend core symbol `swsusp_save`.
- Data structures defined/declared in the C hibernation code.

## Integration points
- Works directly with `cpu.c` and `hibernate.c` to complete the architecture suspend/resume sequence.
- The generic hibernation subsystem provides the page-backup list and calls into these entry points.

## Risks
- This is performance-critical and correctness-critical handwritten assembly; register/offset mismatches would corrupt resume state.
- Only callee-saved registers are explicitly preserved here, relying on the surrounding suspend core contract for the rest.
- Page copying assumes the backup list and page-size constants are correct at resume time.

## Test/build signals
- Successful suspend/resume without register corruption is the essential runtime signal.
- Build-time validation depends on matching structure offsets between C and assembly.
