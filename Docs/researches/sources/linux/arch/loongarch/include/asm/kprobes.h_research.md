# Research: sources/linux/arch/loongarch/include/asm/kprobes.h

## Purpose
Defines the LoongArch-side contract for kprobe single-step and slot ABI. The file comment highlights architecture specific copy of original instruction.

## Important APIs/Data Structures
- macros/constants: __ARCH_WANT_KPROBES_INSN_SLOT, MAX_INSN_SIZE, flush_insn_slot, kretprobe_blacklist_size
- structs: arch_specific_insn, prev_kprobe, kprobe, kprobe_ctlblk
- typedefs/aliases: kprobe_opcode_t
- functions/hooks: kprobe_breakpoint_handler, kprobe_singlestep_handler, arch_remove_kprobe, kprobe_fault_handler

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as kprobe_breakpoint_handler, kprobe_singlestep_handler, arch_remove_kprobe, kprobe_fault_handler. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <asm-generic/kprobes.h>, <asm/inst.h>, <asm/cacheflush.h>
- configuration toggles referenced directly: CONFIG_KPROBES

## Integration Points
Integrated by kernel observability and debug features. Tracing, probes, breakpoints, and BUG/WARN handling all patch or interpret LoongArch instructions through this header.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Signals come from architecture build coverage and from runtime fault, tracing, or interrupt paths reaching the expected handlers without corrupting the saved register frame.
