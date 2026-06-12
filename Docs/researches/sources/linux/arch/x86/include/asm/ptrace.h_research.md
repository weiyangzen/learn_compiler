# Research: sources/linux/arch/x86/include/asm/ptrace.h

## Purpose
Provides a declaration-heavy architecture header for register inspection and ptrace helpers. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `pt_regs`, `fred_cs`, `fred_ss`, `cpuinfo_x86`, `task_struct`, `user_desc`
- Functions/helpers surfaced here: `profile_pc`, `send_sigtrap`, `regs_query_register_offset`, `copy_from_kernel_nofault`, `regs_query_register_name`, `do_get_thread_area`, `do_set_thread_area`, `regs_return_value`, `regs_set_return_value`, `user_mode`, `v8086_mode`, `user_64bit_mode`, ...
- Notable macros/constants: `_ASM_X86_PTRACE_H`, `current_user_stack_pointer`, `compat_user_stack_pointer`, `MAX_REG_OFFSET`, `NR_REG_ARGUMENTS`, `arch_has_single_step`, `arch_has_block_step`, `ARCH_HAS_USER_SINGLE_STEP_REPORT`, `do_set_thread_area_64`

## Control Flow
The header exposes entry points such as `profile_pc`, `send_sigtrap`, `regs_query_register_offset`, `copy_from_kernel_nofault`, `profile_pc` that other x86 code calls as part of its runtime path. Inline helpers like `regs_return_value`, `regs_set_return_value`, `user_mode`, `v8086_mode`, `user_64bit_mode` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_PTRACE_H`, `current_user_stack_pointer`, `compat_user_stack_pointer`, `MAX_REG_OFFSET` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/segment.h`, `asm/page_types.h`, `uapi/asm/ptrace.h`, `asm/paravirt-base.h`, `asm/proto.h`
- Data/type definitions referenced directly: `pt_regs`, `fred_cs`, `fred_ss`, `cpuinfo_x86`, `task_struct`, `user_desc`

## Integration Points
- Bridges kernel-internal code with a user-visible or virtualization ABI via included `uapi` definitions.
- Acts as the call boundary for implementation units that provide `profile_pc`, `send_sigtrap`, `regs_query_register_offset`, `copy_from_kernel_nofault`.
- Its type layouts are consumed across subsystem boundaries; notable structures include `pt_regs`, `fred_cs`, `fred_ss`, `cpuinfo_x86`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere ptrace.h is included.
- Link/build signal: providers and callers of `profile_pc`, `send_sigtrap`, `regs_query_register_offset`, `copy_from_kernel_nofault` must still agree on prototypes and calling convention.
- ABI signal: compat, virtualization, or userspace-facing build/tests should still match the declared layouts and constants.
