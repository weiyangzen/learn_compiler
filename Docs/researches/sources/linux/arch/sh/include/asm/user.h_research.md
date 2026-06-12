# Research: sources/linux/arch/sh/include/asm/user.h

## Purpose
Defines SH user-visible register and FPU state snapshots used by core dumps and ptrace consumers.

## Important APIs/Data Structures
- Key data structures or typed layouts include `struct user_fpu_struct`, `struct user`.
- Important macros and constants include `__ASM_SH_USER_H`.
- Direct include dependencies visible in the file are `<asm/ptrace.h>`, `<asm/page.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- The file mainly shapes runtime behavior indirectly by defining the register layouts, relocation values, or ABI constants that loaders, ptrace, and dump code obey.

## Dependencies
- Direct include dependencies are `<asm/ptrace.h>`, `<asm/page.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- User ABI consumers such as loaders, ptrace, signal delivery, core dumps, or debuggers rely on this contract staying stable.

## Risks
- ABI drift here can break loaders, core dumps, ptrace tools, or FDPIC/vDSO assumptions for existing binaries.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_USER_H` without falling back to generic definitions.
- ABI-facing confidence comes from successful exec, signal delivery, core dumps, ptrace, or module loading on SH binaries that exercise the contract.
- File shape signal: this header is 55 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
