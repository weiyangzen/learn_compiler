# Research: sources/linux/arch/x86/include/asm/proto.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `task_struct`
- Functions/helpers surfaced here: `syscall_init`, `entry_SYSCALL_64`, `entry_SYSCALL_64_safe_stack`, `entry_SYSRETQ_unsafe_stack`, `entry_SYSRETQ_end`, `entry_INT80_32`, `entry_SYSENTER_32`, `__begin_SYSENTER_singlestep_region`, `__end_SYSENTER_singlestep_region`, `entry_SYSENTER_compat`, `__end_entry_SYSENTER_compat`, `entry_SYSCALL_compat`, ...
- Notable macros/constants: `_ASM_X86_PROTO_H`, `entry_SYSCALL_compat`, `entry_SYSENTER_compat`
- External variables/state: `reboot_force`

## Control Flow
The header exposes entry points such as `syscall_init`, `entry_SYSCALL_64`, `entry_SYSCALL_64_safe_stack`, `entry_SYSRETQ_unsafe_stack`, `entry_SYSRETQ_end` that other x86 code calls as part of its runtime path. Macro definitions such as `_ASM_X86_PROTO_H`, `entry_SYSCALL_compat`, `entry_SYSENTER_compat` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/ldt.h`
- Data/type definitions referenced directly: `task_struct`
- External state surfaced here: `reboot_force`

## Integration Points
- Acts as the call boundary for implementation units that provide `syscall_init`, `entry_SYSCALL_64`, `entry_SYSCALL_64_safe_stack`, `entry_SYSRETQ_unsafe_stack`.
- Shares global architecture state such as `reboot_force` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `task_struct`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere proto.h is included.
- Link/build signal: providers and callers of `syscall_init`, `entry_SYSCALL_64`, `entry_SYSCALL_64_safe_stack`, `entry_SYSRETQ_unsafe_stack` must still agree on prototypes and calling convention.
