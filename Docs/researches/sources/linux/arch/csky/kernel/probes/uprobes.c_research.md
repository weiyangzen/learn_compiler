# Research: sources/linux/arch/csky/kernel/probes/uprobes.c

## Purpose
This implementation file provides the uprobes.c architecture-specific runtime logic for sources/linux/arch/csky/kernel/probes. The visible entry points center on `is_swbp_insn`, `uprobe_get_swbp_addr`, `arch_uprobe_analyze_insn`, `arch_uprobe_pre_xol`, and `arch_uprobe_post_xol` and the file uses local macros such as `UPROBE_TRAP_NR` to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `is_swbp_insn`, `uprobe_get_swbp_addr`, `arch_uprobe_analyze_insn`, `arch_uprobe_pre_xol`, `arch_uprobe_post_xol`, `arch_uprobe_xol_was_trapped`, `arch_uprobe_skip_sstep`, `arch_uprobe_abort_xol`, `arch_uretprobe_is_alive`, and `arch_uretprobe_hijack_return_addr`. Important types or declarations: `struct pt_regs`, `struct arch_uprobe`, `struct mm_struct`, `struct uprobe_task`, `struct task_struct`, `struct return_instance`, `enum rp_check`, and `struct notifier_block`. Important constants/macros: `UPROBE_TRAP_NR`. Direct dependencies exposed in the file include `linux/highmem.h`, `linux/ptrace.h`, `linux/uprobes.h`, `asm/cacheflush.h`, and `decode-insn.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `is_swbp_insn`, `uprobe_get_swbp_addr`, `arch_uprobe_analyze_insn`, `arch_uprobe_pre_xol`, and `arch_uprobe_post_xol` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/highmem.h`, `linux/ptrace.h`, `linux/uprobes.h`, `asm/cacheflush.h`, and `decode-insn.h`.

## Integration Points
`sources/linux/arch/csky/kernel/probes/uprobes.c` integrates upward with generic kernel subsystems through exported routines such as `is_swbp_insn`, `uprobe_get_swbp_addr`, `arch_uprobe_analyze_insn`, `arch_uprobe_pre_xol`, `arch_uprobe_post_xol`, and `arch_uprobe_xol_was_trapped` and downward with architecture support from `linux/highmem.h`, `linux/ptrace.h`, `linux/uprobes.h`, `asm/cacheflush.h`, and `decode-insn.h`. It is typically selected when the `sources/linux/arch/csky/kernel/probes` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area.
