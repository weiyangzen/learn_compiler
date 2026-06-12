# Research: sources/linux/arch/x86/include/asm/switch_to.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `task_struct`, `inactive_task_frame`, `fork_frame`, `pt_regs`
- Functions/helpers surfaced here: `ret_from_fork_asm`, `refresh_sysenter_cs`, `update_task_stack`, `kthread_frame_init`
- Notable macros/constants: `_ASM_X86_SWITCH_TO_H`, `switch_to`

## Control Flow
The header exposes entry points such as `ret_from_fork_asm` that other x86 code calls as part of its runtime path. Inline helpers like `refresh_sysenter_cs`, `update_task_stack`, `kthread_frame_init` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SWITCH_TO_H`, `switch_to` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/sched/task_stack.h`, `asm/msr.h`
- Data/type definitions referenced directly: `task_struct`, `inactive_task_frame`, `fork_frame`, `pt_regs`

## Integration Points
- Acts as the call boundary for implementation units that provide `ret_from_fork_asm`.
- Its type layouts are consumed across subsystem boundaries; notable structures include `task_struct`, `inactive_task_frame`, `fork_frame`, `pt_regs`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere switch_to.h is included.
- Link/build signal: providers and callers of `ret_from_fork_asm` must still agree on prototypes and calling convention.
