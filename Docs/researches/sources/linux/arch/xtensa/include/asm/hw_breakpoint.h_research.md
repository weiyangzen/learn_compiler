# Research: sources/linux/arch/xtensa/include/asm/hw_breakpoint.h

## Purpose
Defines Xtensa hardware breakpoint/watchpoint limits and perf breakpoint hooks.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `hw_breakpoint_slots`, `arch_check_bp_in_kernelspace`, `arch_install_hw_breakpoint`, `arch_uninstall_hw_breakpoint`, `hw_breakpoint_pmu_read`, `check_hw_breakpoint`, `clear_ptrace_hw_breakpoint`, `restore_dbreak`.
- Important data structures mentioned here include `struct arch_hw_breakpoint`, `struct perf_event_attr`, `struct perf_event`, `struct pt_regs`, `struct task_struct`, `struct notifier_block`.
- Important macros/constants include `__ASM_XTENSA_HW_BREAKPOINT_H`, `XTENSA_BREAKPOINT_EXECUTE`, `XTENSA_BREAKPOINT_LOAD`, `XTENSA_BREAKPOINT_STORE`.

## Control Flow
- Control flow is configuration-driven; Kconfig reads this file top to bottom and exposes menus, symbols, defaults, and dependencies based on the nested directives.

## Dependencies
- Direct header dependencies: `linux/kdebug.h`, `linux/types.h`, `uapi/linux/hw_breakpoint.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_HAVE_HW_BREAKPOINT`.

## Integration Points
- Integration happens through declarations and constants consumed by adjacent architecture-specific source files.

## Risks
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/kdebug.h`, `linux/types.h`, `uapi/linux/hw_breakpoint.h`.
- Compile-time behavior is steered by local macros such as `__ASM_XTENSA_HW_BREAKPOINT_H`, `XTENSA_BREAKPOINT_EXECUTE`, `XTENSA_BREAKPOINT_LOAD`, `XTENSA_BREAKPOINT_STORE`.
- Configuration sensitivity is visible through `CONFIG_HAVE_HW_BREAKPOINT`.
