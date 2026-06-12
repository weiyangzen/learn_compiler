# Research: sources/linux/arch/riscv/kernel/hibernate-asm.S

## Purpose
Implements the assembly portions of RISC-V hibernation resume: CPU register restore, image restore handoff, and self-relocated page-copy code.

## Important APIs/Data Structures
- `__hibernate_cpu_resume`.
- `hibernate_restore_image`.
- `hibernate_core_restore_code`.
- Uses suspend register/context macros and symbols such as `restore_pblist` and `relocated_restore_code`.

## Control Flow
`hibernate_restore_image` prepares arguments and jumps into the relocated restore code. `hibernate_core_restore_code` runs from a safe temporary page so it can copy the saved image back over the original kernel memory without overwriting itself, then branches to `__hibernate_cpu_resume`. `__hibernate_cpu_resume` restores saved registers/CSRs and resumes the normal suspended kernel execution path.

## Dependencies
Depends on suspend context layout and helpers from `asm/suspend.h`, generated offsets, CSR definitions, and symbols initialized by `hibernate.c`.

## Integration Points
Works with `hibernate.c`, which builds the temporary page tables, relocates this code to a safe page, and supplies the saved SATP and resume entry addresses.

## Risks
- Self-relocating restore code is extremely sensitive to address assumptions and copied state integrity.
- A mismatch between saved suspend context layout and restore macros corrupts resume.

## Test/Build Signals
- Runtime validation is successful hibernation restore on the original boot CPU/hart.
- Symbols exported from `hibernate.c` are an important link-time integration signal.
