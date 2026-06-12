# Research: sources/linux/arch/csky/kernel/probes/kprobes.c

## Purpose
This implementation file provides the kprobes.c architecture-specific runtime logic for sources/linux/arch/csky/kernel/probes. The visible entry points center on `DEFINE_PER_CPU`, `DEFINE_PER_CPU`, `post_kprobe_handler`, `patch_text_cb`, and `patch_text` and the file uses local macros such as `pr_fmt`, `TRACE_MODE_SI`, `TRACE_MODE_MASK`, and `TRACE_MODE_RUN` to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `DEFINE_PER_CPU`, `post_kprobe_handler`, `patch_text_cb`, `patch_text`, `arch_prepare_ss_slot`, `arch_prepare_simulate`, `arch_simulate_insn`, `arch_prepare_kprobe`, `arch_arm_kprobe`, and `arch_disarm_kprobe`. Important types or declarations: `struct kprobe`, `struct kprobe_ctlblk`, `struct pt_regs`, and `struct csky_insn_patch`. Important constants/macros: `pr_fmt`, `TRACE_MODE_SI`, `TRACE_MODE_MASK`, and `TRACE_MODE_RUN`. Direct dependencies exposed in the file include `linux/kprobes.h`, `linux/extable.h`, `linux/slab.h`, `linux/stop_machine.h`, `asm/ptrace.h`, `linux/uaccess.h`, `asm/sections.h`, `asm/cacheflush.h`, and `decode-insn.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `DEFINE_PER_CPU`, `post_kprobe_handler`, `patch_text_cb`, `patch_text`, and `arch_prepare_ss_slot` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/kprobes.h`, `linux/extable.h`, `linux/slab.h`, `linux/stop_machine.h`, `asm/ptrace.h`, `linux/uaccess.h`, `asm/sections.h`, `asm/cacheflush.h`, and `decode-insn.h`.

## Integration Points
`sources/linux/arch/csky/kernel/probes/kprobes.c` integrates upward with generic kernel subsystems through exported routines such as `DEFINE_PER_CPU`, `post_kprobe_handler`, `patch_text_cb`, `patch_text`, `arch_prepare_ss_slot`, and `arch_prepare_simulate` and downward with architecture support from `linux/kprobes.h`, `linux/extable.h`, `linux/slab.h`, `linux/stop_machine.h`, `asm/ptrace.h`, and `linux/uaccess.h`. It is typically selected when the `sources/linux/arch/csky/kernel/probes` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths. This file touches fault-tolerant copy or user-access style paths, so error handling around inaccessible memory is a concrete correctness risk.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area.
