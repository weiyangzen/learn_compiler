# Research: sources/linux/arch/nios2/include/uapi/asm/ptrace.h

## Purpose
This header provides register-frame layout and ptrace-visible access definitions for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Key types or state carriers include `user_pt_regs`.
- Important macros and constants include `_UAPI_ASM_NIOS2_PTRACE_H`, `PTR_R0`, `PTR_R1`, `PTR_R2`, `PTR_R3`, `PTR_R4`.
- The file is built around dependencies from `<linux/types.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<linux/types.h>`.

## Integration Points
- This UAPI file is part of the Nios II userspace ABI surface exported by `sources/linux/arch/nios2/include/uapi/asm/Kbuild`.
- Kernel-side signal, ptrace, module, and syscall code in `sources/linux/arch/nios2/kernel/` must stay consistent with these layouts and numbers.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `_UAPI_ASM_NIOS2_PTRACE_H`, `PTR_R0`, `PTR_R1`, `PTR_R2`, `PTR_R3`, `PTR_R4` without needing fallback generic definitions.
- Userspace-facing validation comes from successful header export and ABI consumers such as debuggers, signal delivery, or syscall entry remaining aligned.
