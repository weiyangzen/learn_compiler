# Research: sources/linux/arch/sparc/kernel/sun4v_ivec.S

## Purpose
This assembly file implements Sun4v interrupt-vector handlers for CPU mondos, device mondos, resumable error queues, and non-resumable error queues. It is the first-stage queue consumer between the hypervisor-delivered interrupt state and higher-level SPARC/Linux handlers.

## Important APIs/data structures
- Entry points: `sun4v_cpu_mondo`, `sun4v_dev_mondo`, `sun4v_res_mondo`, `sun4v_nonres_mondo`.
- Queue state accessed through ASI queue registers such as `INTRQ_*_HEAD` and `INTRQ_*_TAIL`.
- Per-CPU trap metadata in `trap_block` and fields like `TRAP_PER_CPU_CPU_MONDO_PA`, `*_QMASK`, `*_KBUF_PA`.
- Shared kernel hooks: `sun4v_resum_error`, `sun4v_resum_overflow`, `sun4v_nonresum_error`, `sun4v_nonresum_overflow`.
- IRQ signaling: `TRAP_LOAD_IRQ_WORK_PA`, `ivector_table_pa`, `%set_softint`, `PIL_DEVICE_IRQ`.

## Control flow
- Each handler compares queue head and tail offsets; if empty it immediately `retry`s the trap.
- CPU mondo handling fetches the per-CPU mondo block, increments `cpu_mondo_counter`, loads the 3-word cross-call payload, advances the queue head, and jumps directly to the encoded xcall handler PC.
- Device mondo handling reads the interrupt vector/cookie, advances the queue head, writes the decoded bucket address into irq-work storage, and raises a software interrupt at `PIL_DEVICE_IRQ`.
- Resumable and non-resumable error handlers copy the full 64-byte queue entry into a kernel-side buffer, advance the queue head, switch into the regular trap wrapper with interrupts blocked, and call the corresponding C logging routine. If the kernel buffer slot is already occupied, they collapse the queue to tail=head and call the overflow routine instead.

## Dependencies
- Sun4v trap block layout and interrupt queue register definitions.
- C-side IRQ work and error-reporting infrastructure.
- The SPARC trap-enter assembly framework (`etrap_irq`, `rtrap_irq`, `retry`).

## Integration points
- CPU mondo delivery feeds directly into the xcall system implemented in `smp_64.c`.
- Device mondos bridge hypervisor interrupt vectors into the SPARC/Linux IRQ descriptor path.
- Error mondo handlers provide the architecture’s handoff from hypervisor queue entries to detailed C reporting and recovery logic.

## Risks
- Queue head advancement must remain synchronized with hypervisor expectations; any mismatch causes repeated traps or lost interrupts.
- CPU mondo jump targets are decoded from queue payloads and assume trusted producer semantics.
- Overflow handling intentionally drops queued detail to preserve forward progress, so diagnostics can be lossy under storms.

## Test/build signals
- Build signal is successful assembly with the Sun4v trap framework.
- Runtime signals include increasing `cpu_mondo_counter`, working device IRQ delivery, and visible error reports from the C handlers.
- Queue-empty `retry` behavior and software-interrupt signaling are critical integration correctness points.
