# Research: sources/linux/arch/sparc/include/asm/trap_block.h

## Purpose
The SPARC64 per-CPU trap block layout shared by low-level trap handlers and per-CPU state setup.

## Important APIs/Data Structures
- Key macros/constants: `TRAP_PER_CPU_THREAD`, `TRAP_PER_CPU_PGD_PADDR`, `TRAP_PER_CPU_CPU_MONDO_PA`, `TRAP_PER_CPU_DEV_MONDO_PA`, `TRAP_PER_CPU_RESUM_MONDO_PA`, `TRAP_PER_CPU_RESUM_KBUF_PA`, `TRAP_PER_CPU_NONRESUM_MONDO_PA`, `TRAP_PER_CPU_NONRESUM_KBUF_PA`, and 23 more.
- Exported or inline entry points: `__attribute__`, `init_cur_cpu_trap`, `setup_tba`, `real_hard_smp_processor_id`.
- Important data structures/types: `thread_info`, `trap_per_cpu`, `hv_fault_status`, `cpuid_patch_entry`, `sun4v_1insn_patch_entry`, `sun4v_2insn_patch_entry`.

## Control Flow
This header participates in trap-time control flow. Entry usually starts in assembly or firmware-facing code, snapshots minimal CPU state into the declared layout or through the exported macros, and hands off to architecture C helpers only after the SPARC-specific state is made coherent.

## Dependencies
- Direct includes: `<linux/threads.h>`, `<asm/hypervisor.h>`, `<asm/asi.h>`, `<asm/scratchpad.h>`.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It is shared across trap assembly, per-CPU state initialization, TSB/user-window management, and hypervisor or firmware handoff code.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Trap-frame and register-window layout changes have especially high blast radius because both C and assembly code consume them.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
