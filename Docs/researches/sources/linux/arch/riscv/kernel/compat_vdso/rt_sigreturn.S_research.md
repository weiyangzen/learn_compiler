# Research: sources/linux/arch/riscv/kernel/compat_vdso/rt_sigreturn.S

## Purpose
Provides the compat VDSO signal-return trampoline by reusing the generic RISC-V VDSO implementation.

## Important APIs/Data Structures
- Thin include wrapper around `../vdso/rt_sigreturn.S`.

## Control Flow
This file has no unique logic; it places the generic VDSO signal-return assembly into the compat image so compat signal setup code can branch to it.

## Dependencies
Depends on the generic VDSO `rt_sigreturn` assembly and the compat VDSO build.

## Integration Points
Directly paired with `compat_signal.c`, which loads the compat VDSO `rt_sigreturn` symbol into `regs->ra` during signal delivery.

## Risks
- Any mismatch between the compat signal frame ABI and the included trampoline’s syscall expectations would break signal return.

## Test/Build Signals
- Listed in `compat_vdso-syms`, exported into the final compat VDSO, and surfaced in generated offset headers.
