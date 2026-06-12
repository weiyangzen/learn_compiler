# Research: sources/linux/arch/loongarch/kernel/kprobes.c

## Purpose
Implements the LoongArch `kprobes` backend: preparing probe sites, planting/removing breakpoint instructions, single-stepping or simulating the original instruction, and recovering from nested probe hits and probe-time faults.

## Important APIs/data structures
- `DEFINE_PER_CPU(struct kprobe *, current_kprobe)` and `DEFINE_PER_CPU(struct kprobe_ctlblk, kprobe_ctlblk)` hold active per-CPU probe state.
- `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `arch_disarm_kprobe()`, and `arch_remove_kprobe()` are the architecture hooks exported to generic kprobes.
- `kprobe_breakpoint_handler()`, `kprobe_singlestep_handler()`, and `kprobe_fault_handler()` are trap-side entry points invoked from the exception path.
- `p->ainsn` stores either an out-of-line instruction slot plus restore address or a simulation-only marker.

## Control flow
- Probe registration copies and decodes the target instruction. Unsupported instructions are rejected, simulated instructions skip slot allocation, and ordinary instructions get a temporary slot containing the original instruction plus a single-step breakpoint.
- Arming replaces the instruction in text with `BRK_KPROBE_BP`; disarming restores the original opcode.
- On breakpoint hit, the handler disables preemption, resolves the probe from `regs->csr_era`, runs the optional pre-handler, then either redirects `csr_era` into the slot for single-step or simulates the instruction directly.
- Post-step handling restores IRQ state, restores the architectural PC if needed, calls the optional post-handler, and clears current probe state.
- Fault handling during the single-step path rewinds execution back to the original instruction address so the normal fault path can proceed.

## Dependencies
- Generic kprobe APIs from `<linux/kprobes.h>` and trap integration via `<linux/kdebug.h>`.
- LoongArch breakpoint encodings and instruction helpers from `<asm/break.h>` and instruction simulation/slot helpers supplied elsewhere in the arch code.
- Trap routing in `traps.c`, which dispatches `BRK_KPROBE_BP` and `BRK_KPROBE_SSTEPBP`.

## Integration points
- Blacklists `__irqentry_text` via `arch_populate_kprobe_blacklist()` so fragile exception entry text is not probed.
- Uses `pt_regs` manipulation (`csr_era`, `csr_prmd`) to drive execution flow without generic single-step hardware support.
- Shares exception space with kgdb and uprobes, so correctness depends on `traps.c` breakpoint dispatch ordering.

## Risks
- Incorrect decode or simulation support would corrupt control flow at probed sites.
- The code relies on IRQ masking while stepping out-of-line; mistakes there can single-step into interrupt handlers.
- Reentry handling is intentionally narrow; unexpected recursive states trigger warnings and can leave debugging difficult.

## Test/build signals
- Built as part of LoongArch kernel trap/debug support when kprobes are enabled.
- `NOKPROBE_SYMBOL()` annotations show functions that must stay outside probe coverage.
- Runtime signals are mostly trap-path behavior: successful probe hits, correct blacklist exposure, and absence of warnings about reentered probes.
