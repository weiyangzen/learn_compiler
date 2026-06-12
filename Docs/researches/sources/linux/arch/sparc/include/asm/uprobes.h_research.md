# Research: sources/linux/arch/sparc/include/asm/uprobes.h

## Purpose
SPARC uprobes instruction-format contract, breakpoint opcodes, and arch hook declarations.

## Important APIs/Data Structures
- Key macros/constants: `MAX_UINSN_BYTES`, `UPROBE_XOL_SLOT_BYTES`, `UPROBE_SWBP_INSN_SIZE`, `UPROBE_SWBP_INSN`, `UPROBE_STP_INSN`, `ANNUL_BIT`.
- Exported or inline entry points: `arch_uprobe_analyze_insn`, `arch_uprobe_pre_xol`, `arch_uprobe_post_xol`, `arch_uprobe_xol_was_trapped`, `arch_uprobe_exception_notify`, `arch_uprobe_abort_xol`.
- Important data structures/types: `arch_uprobe`, `arch_uprobe_task`, `task_struct`, `notifier_block`, `mm_struct`, `pt_regs`, `uprobe_opcode_t`.

## Control Flow
The flow is register decoding and result encoding. Generic tracing, audit, seccomp, and restart logic call these helpers to identify whether a trap frame is a syscall frame, extract the syscall number or arguments, and mark success or failure by manipulating the architecture carry bits.

## Dependencies
- Direct includes: none; callers must arrive with the right basic type and platform context already available.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It connects generic uprobes core logic to SPARC instruction sizing, software-breakpoint opcodes, and XOL handling hooks.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
