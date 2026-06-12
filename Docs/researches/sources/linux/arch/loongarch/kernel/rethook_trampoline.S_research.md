# Research: sources/linux/arch/loongarch/kernel/rethook_trampoline.S

## Purpose
Implements the LoongArch return-hook trampoline that captures a return context as `pt_regs`, delegates return-address selection to C, then resumes execution at the chosen address.

## Important APIs/data structures
- `arch_rethook_trampoline` is the only symbol defined.
- Local macros `save_all_base_regs` and `restore_all_base_regs` preserve the non-scratch register state and selected CRMD bits into a `pt_regs`-sized stack frame.

## Control flow
- The trampoline allocates `PT_SIZE`, saves general registers and CRMD privilege/interrupt bits, stores the post-frame stack pointer into `PT_R3`, and passes the synthetic `pt_regs` to `arch_rethook_trampoline_callback`.
- The callback returns the real next return address in `a0`; the trampoline moves that into `ra`, restores register and CRMD state, frees the frame, and jumps to `ra`.

## Dependencies
- Register-frame offsets from `<asm/stackframe.h>` and the callback implemented in `rethook.c`.

## Integration points
- Central execution handoff point for generic rethook on LoongArch.

## Risks
- Partial CSR save/restore is intentional and must remain matched to the rethook ABI assumptions.
- Any change to `pt_regs` layout requires synchronized offset updates through generated headers.

## Test/build signals
- Runtime correctness is visible when return-hook users execute without corrupting return values or privilege/interrupt state.
