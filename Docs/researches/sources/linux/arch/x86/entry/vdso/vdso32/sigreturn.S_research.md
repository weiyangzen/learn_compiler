# Research: sources/linux/arch/x86/entry/vdso/vdso32/sigreturn.S

## Purpose
Implements the 32-bit vDSO signal-return trampolines `__kernel_sigreturn` and `__kernel_rt_sigreturn`, including CFI metadata that unwinders and debuggers can use to interpret signal frames.

## Important APIs/Data Structures
Important symbols are `__kernel_sigreturn`, `__kernel_rt_sigreturn`, and the landing pads `vdso32_sigreturn_landing_pad` and `vdso32_rt_sigreturn_landing_pad`. The `STARTPROC_SIGNAL_FRAME` macro encodes DWARF CFI offsets for i386 signal-context fields like `eip`, `eax`, `esp`, segment registers, and optionally `eflags`.

## Control Flow
`__kernel_sigreturn` pops the pretcode-adjusted return value into `%eax`, loads `__NR_sigreturn`, executes `int $0x80`, and falls into an undefined-instruction landing pad. `__kernel_rt_sigreturn` does the same without the initial pop and uses `__NR_rt_sigreturn`. Both rely on the kernel to recognize the landing-pad IP when validating vDSO sigreturn use.

## Dependencies
Depends on 32-bit syscall numbers, signal-frame layout constants from `asm/asm-offsets.h`, and toolchain CFI support details. The file documents a current libgcc unwinder bug and intentionally preserves exact instruction byte sequences and a leading `nop` to keep the fallback unwinder path working.

## Integration Points
The exported symbols are listed in `vdso32.lds.S`, mapped into 32-bit processes by `vma.c`, and recognized by `arch_syscall_is_vdso_sigreturn()` through the recorded landing-pad offsets in the `vdso_image`.

## Risks
This file carries an explicit tooling workaround: changing the first few bytes or removing the pre-entry `nop` can break libgcc’s legacy signal-frame unwinder. It is also ABI-sensitive because user-space unwinders, debuggers, and the kernel’s sigreturn detection all depend on these tiny trampolines.

## Test/Build Signals
Build signals are successful assembly with valid DWARF CFI and exported landing-pad symbols. Runtime signals are correct signal return for 32-bit processes, successful stack unwinding through signal frames, and kernel recognition of vDSO sigreturn IPs.
