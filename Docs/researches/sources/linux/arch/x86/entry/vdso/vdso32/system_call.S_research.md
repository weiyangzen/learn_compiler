# Research: sources/linux/arch/x86/entry/vdso/vdso32/system_call.S

## Purpose
Implements the 32-bit x86 vDSO syscall trampoline `__kernel_vsyscall`, which gives user space a single ABI entrypoint that can use `SYSENTER`, compat `SYSCALL`, or `int $0x80` depending on CPU support and kernel patching.

## Important APIs/Data Structures
Important symbols are `__kernel_vsyscall` and `int80_landing_pad`. The code uses `ALTERNATIVE` patching to replace the body with `int $0x80; ret`, `movl %esp,%ebp; sysenter`, or `movl %ecx,%ebp; syscall` depending on `X86_FEATURE_SYSFAST32` and `X86_FEATURE_SYSCALL32`.

## Control Flow
The trampoline optionally becomes a one-instruction `int $0x80` path on hardware without fast syscall support. Otherwise it saves `%ecx`, `%edx`, and `%ebp`, reshuffles registers so the kernel can reconstruct state, executes the patched fast entry instruction, and if control returns through the int80 landing pad, restores registers and returns to the caller.

## Dependencies
Depends on CPU-feature alternatives, the compat entry assembly in `entry_64_compat.S` or the 32-bit native kernel entry path, and the CFI annotations in `asm/dwarf2.h`. It also encodes historical Android/Bionic compatibility quirks in the exact register reshuffle.

## Integration Points
This symbol is the 32-bit user ABI fast-syscall entry distributed through `AT_SYSINFO`. Kernel-side fast-return logic in `syscall_32.c` expects IP to land on `int80_landing_pad`, and the linker script exports `__kernel_vsyscall` as the vDSO entry point.

## Risks
This tiny trampoline is ABI-critical and historically burdened by broken user-space assumptions. Any change in saved registers, CFI, or landing-pad placement can break old libc implementations, restart behavior, or fast-return validation in the kernel.

## Test/Build Signals
Build signals are correct alternative patch sites and exported symbol layout in the 32-bit vDSO image. Runtime signals are working fast syscalls through `AT_SYSINFO`, correct fallback to `int $0x80`, and successful register restoration after return to user code.
