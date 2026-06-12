# Research: sources/linux/arch/x86/include/asm/sigframe.h

## Purpose
Provides a declaration-heavy architecture header for signal frame and context ABI. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `sigframe_ia32`, `sigcontext_32`, `_fpstate_32`, `rt_sigframe_ia32`, `siginfo`, `ucontext_ia32`, `rt_sigframe`, `ucontext`, ...
- Notable macros/constants: `_ASM_X86_SIGFRAME_H`, `sigframe_ia32`, `rt_sigframe_ia32`, `ucontext_ia32`

## Control Flow
Macro definitions such as `_ASM_X86_SIGFRAME_H`, `sigframe_ia32`, `rt_sigframe_ia32`, `ucontext_ia32` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `uapi/asm/sigcontext.h`, `asm/siginfo.h`, `asm/ucontext.h`, `linux/compat.h`, `asm/ia32.h`
- Data/type definitions referenced directly: `sigframe_ia32`, `sigcontext_32`, `_fpstate_32`, `rt_sigframe_ia32`, `siginfo`, `ucontext_ia32`, `rt_sigframe`, `ucontext`, ...

## Integration Points
- Bridges kernel-internal code with a user-visible or virtualization ABI via included `uapi` definitions.
- Its type layouts are consumed across subsystem boundaries; notable structures include `sigframe_ia32`, `sigcontext_32`, `_fpstate_32`, `rt_sigframe_ia32`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere sigframe.h is included.
- ABI signal: compat, virtualization, or userspace-facing build/tests should still match the declared layouts and constants.
