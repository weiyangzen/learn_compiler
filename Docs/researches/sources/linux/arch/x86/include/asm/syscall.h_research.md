# Research: sources/linux/arch/x86/include/asm/syscall.h

## Purpose
Provides a declaration-heavy architecture header for system-call ABI glue. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `pt_regs`
- Functions/helpers surfaced here: `ia32_sys_call`, `x32_sys_call`, `x64_sys_call`, `do_syscall_64`, `do_int80_emulation`, `do_int80_syscall_32`, `do_fast_syscall_32`, `do_SYSENTER_32`, `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, ...
- Notable macros/constants: `_ASM_X86_SYSCALL_H`
- External variables/state: `sys_call_table`

## Control Flow
The header exposes entry points such as `ia32_sys_call`, `x32_sys_call`, `x64_sys_call`, `do_syscall_64`, `do_int80_emulation` that other x86 code calls as part of its runtime path. Inline helpers like `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, `syscall_get_return_value` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SYSCALL_H` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `uapi/linux/audit.h`, `linux/sched.h`, `linux/err.h`, `asm/thread_info.h`, `asm/unistd.h`
- Data/type definitions referenced directly: `pt_regs`
- External state surfaced here: `sys_call_table`

## Integration Points
- Bridges kernel-internal code with a user-visible or virtualization ABI via included `uapi` definitions.
- Acts as the call boundary for implementation units that provide `ia32_sys_call`, `x32_sys_call`, `x64_sys_call`, `do_syscall_64`.
- Shares global architecture state such as `sys_call_table` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `pt_regs`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere syscall.h is included.
- Link/build signal: providers and callers of `ia32_sys_call`, `x32_sys_call`, `x64_sys_call`, `do_syscall_64` must still agree on prototypes and calling convention.
- ABI signal: compat, virtualization, or userspace-facing build/tests should still match the declared layouts and constants.
