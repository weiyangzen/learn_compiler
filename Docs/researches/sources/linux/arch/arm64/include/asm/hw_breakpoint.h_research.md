# Research: sources/linux/arch/arm64/include/asm/hw_breakpoint.h

## Purpose
Defines arm64 hardware breakpoint/watchpoint register encodings, state structures, slot limits, and the architecture hooks used by perf, ptrace, and debug exceptions.

## Important APIs/Data Structures
- Structs: `arch_hw_breakpoint_ctrl`, `arch_hw_breakpoint`, `task_struct`, `notifier_block`, `perf_event_attr`, `perf_event`, `pmu`.
- Functions and entry points: `encode_ctrl_reg`, `decode_ctrl_reg`, `hw_breakpoint_thread_switch`, `ptrace_hw_copy_thread`, `get_num_brps`, `get_num_wrps`, `cpu_suspend_set_dbg_restorer`, `arch_bp_generic_fields`, ....
- Important macros/constants: `__ASM_HW_BREAKPOINT_H`, `AARCH64_BREAKPOINT_EL1`, `AARCH64_BREAKPOINT_EL0`, `DBG_HMC_HYP`, `ARM_BREAKPOINT_EXECUTE`, `ARM_BREAKPOINT_LOAD`, `ARM_BREAKPOINT_STORE`, `ARM_BREAKPOINT_LEN_1`, `ARM_BREAKPOINT_LEN_2`, `ARM_BREAKPOINT_LEN_3`, ....

## Control Flow
The inline helpers encode and decode control registers and derive the available number of breakpoint/watchpoint slots from sanitized CPU feature registers. The rest of the file advertises the install, uninstall, parse, and thread-switch hooks implemented elsewhere.

## Dependencies
- Direct header dependencies: `<asm/cputype.h>`, `<asm/cpufeature.h>`, `<asm/sysreg.h>`, `<asm/virt.h>`.
- Configuration gates visible in this file: `CONFIG_CPU_PM`, `CONFIG_HAVE_HW_BREAKPOINT`.

## Integration Points
Directly tied to perf hardware breakpoints, ptrace register transfer, exception notification, and CPU suspend debug-state restore paths.

## Risks
Debug register programming is privileged and per-CPU. Mis-encoding privilege or length bits can trap the wrong addresses or break kernel stepping.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_CPU_PM`, `CONFIG_HAVE_HW_BREAKPOINT`, so meaningful coverage depends on building the relevant arm64 configurations.
