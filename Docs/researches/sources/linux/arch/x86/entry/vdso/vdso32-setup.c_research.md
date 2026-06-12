# Research: sources/linux/arch/x86/entry/vdso/vdso32-setup.c

## Purpose
Owns the boot-time and sysctl policy for enabling or disabling the 32-bit x86 vDSO on both 32-bit kernels and 64-bit kernels that support 32-bit compatibility processes.

## Important APIs/Data Structures
Important elements are the global `vdso32_enabled`, the boot-parameter parser `vdso32_setup`, the sysctl table `vdso_table`, and the init hook `ia32_binfmt_init`. The file also aliases `vdso=` to `vdso32=` on `CONFIG_X86_32` for compatibility.

## Control Flow
Boot parameter parsing updates `vdso32_enabled` and clamps it to `0` or `1`, warning on older unsupported values. If sysctl support is enabled, `ia32_binfmt_init` registers the control under `abi/vsyscall32` on x86-64 or `vm/vdso_enabled` on 32-bit kernels.

## Dependencies
Depends on generic setup-param infrastructure, sysctl registration, and the runtime mapping logic in `vma.c` that reads `vdso32_enabled`. It also depends on build configuration such as `CONFIG_COMPAT_VDSO`, `CONFIG_X86_32`, and `CONFIG_SYSCTL`.

## Integration Points
This file is the policy knob front-end for 32-bit vDSO mapping. It affects whether compat or native 32-bit processes get their fast user entry points mapped at exec time.

## Risks
The logic is straightforward, but it carries ABI-facing policy. Wrong defaults or registration paths can unexpectedly disable the 32-bit vDSO and push legacy processes onto slower or less compatible syscall paths.

## Test/Build Signals
Build signals are presence of the init hook and, when enabled, the sysctl path. Runtime signals are that boot parameters and sysctl writes change whether 32-bit processes receive the vDSO mapping and corresponding fast syscall/time interfaces.
