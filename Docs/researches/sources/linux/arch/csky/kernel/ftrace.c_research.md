# Research: sources/linux/arch/csky/kernel/ftrace.c

## Purpose
This implementation file provides the ftrace.c architecture-specific runtime logic for sources/linux/arch/csky/kernel. The visible entry points center on `make_jbsr`, `ftrace_check_current_nop`, `ftrace_modify_code`, `ftrace_make_call`, and `ftrace_make_nop` and the file uses local macros such as `NOP`, `NOP32_HI`, `NOP32_LO`, and `PUSH_LR` to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `make_jbsr`, `ftrace_check_current_nop`, `ftrace_modify_code`, `ftrace_make_call`, `ftrace_make_nop`, `ftrace_update_ftrace_func`, `ftrace_modify_call`, `prepare_ftrace_return`, `ftrace_enable_ftrace_graph_caller`, and `ftrace_disable_ftrace_graph_caller`. Important types or declarations: `struct dyn_ftrace`, `struct module`, and `struct ftrace_modify_param`. Important constants/macros: `NOP`, `NOP32_HI`, `NOP32_LO`, `PUSH_LR`, `MOVIH_LINK`, `ORI_LINK`, `JSR_LINK`, and `BSR_LINK`. Direct dependencies exposed in the file include `linux/ftrace.h`, `linux/uaccess.h`, `linux/stop_machine.h`, and `asm/cacheflush.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `make_jbsr`, `ftrace_check_current_nop`, `ftrace_modify_code`, `ftrace_make_call`, and `ftrace_make_nop` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/ftrace.h`, `linux/uaccess.h`, `linux/stop_machine.h`, and `asm/cacheflush.h`. Conditional behavior is gated by `CONFIG_CPU_HAS_ICACHE_INS`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_DYNAMIC_FTRACE_WITH_REGS`, and `CONFIG_FUNCTION_GRAPH_TRACER`.

## Integration Points
`sources/linux/arch/csky/kernel/ftrace.c` integrates upward with generic kernel subsystems through exported routines such as `make_jbsr`, `ftrace_check_current_nop`, `ftrace_modify_code`, `ftrace_make_call`, `ftrace_make_nop`, and `ftrace_update_ftrace_func` and downward with architecture support from `linux/ftrace.h`, `linux/uaccess.h`, `linux/stop_machine.h`, and `asm/cacheflush.h`. It is typically selected when the `sources/linux/arch/csky/kernel` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths. Conditional compilation via `CONFIG_CPU_HAS_ICACHE_INS`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_DYNAMIC_FTRACE_WITH_REGS`, and `CONFIG_FUNCTION_GRAPH_TRACER` can hide build or runtime regressions in less common configurations. This file touches fault-tolerant copy or user-access style paths, so error handling around inaccessible memory is a concrete correctness risk.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area. Important coverage should include configurations gated by `CONFIG_CPU_HAS_ICACHE_INS`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_DYNAMIC_FTRACE_WITH_REGS`, and `CONFIG_FUNCTION_GRAPH_TRACER`.
