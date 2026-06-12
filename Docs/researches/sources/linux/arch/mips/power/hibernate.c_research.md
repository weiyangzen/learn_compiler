# Research: sources/linux/arch/mips/power/hibernate.c

## Purpose
This file implements the MIPS architecture-specific resume hook for software suspend. It ensures TLB state is safe before transferring control to the low-level image restore routine.

## Important APIs/data structures
- `swsusp_arch_resume()`: architecture resume entry point.
- External `restore_image()`: low-level page-copy-and-register-restore routine defined in assembly.

## Control flow
When the generic hibernation core calls `swsusp_arch_resume()`, the function flushes all TLB entries with `local_flush_tlb_all()` to avoid address translation mismatches during or after the image restore, then jumps into `restore_image()` and returns its result.

## Dependencies
- Linux suspend framework.
- MIPS TLB flush helpers.
- Assembly resume implementation in `hibernate_asm.S`.

## Integration points
- Serves as the C-to-assembly bridge for the resume path.
- Relies on the page-backup list and saved registers managed by the surrounding hibernation core and `cpu.c`.

## Risks
- This file assumes a full TLB flush is sufficient to make the restore path safe; any missed CPU state elsewhere would still break resume.
- The control transfer to `restore_image()` is one-way in practice; debugging failures here usually requires analyzing the assembly path.

## Test/build signals
- Correct resume from hibernation without TLB-related crashes is the direct validation signal.
