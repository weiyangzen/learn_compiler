# Research: sources/linux/arch/sparc/kernel/ivec.S

## Purpose
Implements the SPARC64 interrupt-vector trap handler that receives either device interrupt vectors or cross-call payloads and routes them into the per-CPU IRQ work list or directly into a function call.

## Important APIs/Data Structures
- Main entry point is `do_ivec`.
- Uses interrupt receive registers `ASI_INTR_R` and `ASI_INTR_RECEIVE`.
- Consumes `ivector_table_pa` and the per-CPU `irq_worklist_pa` slot loaded through `TRAP_LOAD_IRQ_WORK_PA`.

## Control Flow
- Read the interrupt vector from receive register space.
- If the low word is below `KERNBASE`, treat it as a device vector: acknowledge receive, translate the vector index into an `ino_bucket` physical address, splice it onto the per-CPU irq-work chain, raise the device softint, and `retry`.
- Otherwise treat it as a cross-call payload: read the remaining data registers, acknowledge receipt, and jump directly to the supplied function pointer.

## Dependencies
- Depends on the exact `ino_bucket` layout and per-CPU IRQ work storage shared with `irq_64.c`.
- Uses trap macros and ASI register definitions from the SPARC64 assembly environment.

## Integration Points
- First-level hardware vector receiver for SPARC64 device interrupts and fast cross-calls.
- Feeds `irq_64.c::handler_irq()` indirectly via the softint queue.

## Risks
- Misclassifying a vector vs cross-call would either jump to garbage or lose an interrupt.
- Queue linkage uses physical addresses and shared assembly/C structure layout, so offset drift is dangerous.

## Test/Build Signals
- Build signal is successful assembly with the expected trap macros.
- Runtime signals are working device IRQ delivery and fast SMP cross-calls without stuck pending vectors.
