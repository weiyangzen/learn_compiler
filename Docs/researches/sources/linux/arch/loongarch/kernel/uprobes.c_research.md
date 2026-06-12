# Research: sources/linux/arch/loongarch/kernel/uprobes.c

## Purpose
This file provides the LoongArch architecture backend for uprobes and uretprobes. It validates probeable instructions, sets up execute-out-of-line (XOL) slots, handles single-step emulation, and redirects return addresses for uretprobes.

## Important APIs/Data Structures
Key entry points include `arch_uprobe_analyze_insn()`, `arch_uprobe_pre_xol()`, `arch_uprobe_post_xol()`, `arch_uprobe_abort_xol()`, `arch_uprobe_skip_sstep()`, `arch_uretprobe_hijack_return_addr()`, and `arch_uprobe_copy_ixol()`. It uses `struct arch_uprobe`, `struct uprobe_task`, `struct pt_regs`, and probe notifiers such as `uprobe_pre_sstep_notifier()`.

## Control Flow
Instruction analysis rejects unaligned probe addresses and unsupported instructions, then either marks the instruction for simulation or copies it into the XOL slot and appends a software breakpoint. At runtime, pre-XOL saves the thread trap number and redirects `ERA` to the XOL address, post-XOL restores trap state and advances the original PC, and the singlestep path either simulates the original instruction or lets notifier-based handlers complete.

## Dependencies
The implementation depends on architecture instruction helpers such as `insns_not_supported()`, `insns_need_simulation()`, `arch_simulate_insn()`, and breakpoint encodings like `UPROBE_XOLBP_INSN`. It also uses cache maintenance through `flush_icache_range()` after writing XOL code.

## Integration Points
This is the architecture hook set consumed by the generic uprobe core. It integrates with task thread state (`thread.trap_nr`), return-probe chaining logic, and the generic single-step notifier flow.

## Risks
The file assumes its instruction classifier correctly identifies cases that require simulation; missing one would execute an unsafe instruction from the XOL slot. Trap-number spoofing with `UPROBE_TRAP_NR` is simple but fragile if exception handling semantics change.

## Test/Build Signals
Behavioral signals are successful probing of aligned user instructions, correct return-address hijacking for uretprobes, and no stale I-cache after `arch_uprobe_copy_ixol()`. Build success requires the LoongArch instruction helper layer to export the expected probe-analysis predicates.
