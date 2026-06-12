# Research: sources/linux/arch/mips/include/asm/kprobes.h

## Purpose
Kernel Probes (KProbes). It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Key structs include `struct kprobe`, `struct pt_regs`, `struct arch_specific_insn`, `struct prev_kprobe`, `struct kprobe_ctlblk`. Important unions include `union mips_instruction`. Typedef aliases include `kprobe_opcode_t`. Exported entry points include `arch_remove_kprobe()`, `kprobe_fault_handler()`. The macro surface is anchored by `MAX_INSN_SIZE`, `flush_insn_slot`, `kretprobe_blacklist_size`, `SKIP_DELAYSLOT`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `arch_remove_kprobe()`, `kprobe_fault_handler()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are `asm-generic/kprobes.h`, `linux/ptrace.h`, `linux/types.h`, `asm/cacheflush.h`, `asm/kdebug.h`, `asm/inst.h`. Compile-time variation is controlled by `CONFIG_KPROBES`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 76 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
