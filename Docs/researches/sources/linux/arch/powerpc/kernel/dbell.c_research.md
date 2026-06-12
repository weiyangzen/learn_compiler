# Research: sources/linux/arch/powerpc/kernel/dbell.c

## Purpose
Implements the asynchronous doorbell interrupt handler used for inter-processor notifications on PowerPC SMP systems.

## Important APIs/data structures
- `DEFINE_INTERRUPT_HANDLER_ASYNC(doorbell_exception)`: one SMP implementation and one non-SMP fallback.
- Uses per-CPU `irq_stat.doorbell_irqs`, `trace_doorbell_entry/exit`, `kvmppc_clear_host_ipi()`, and `smp_ipi_demux_relaxed()`.

## Control flow
- On SMP builds the handler saves previous IRQ regs, traces entry, performs `ppc_msgsync()`, conditionally enables hard IRQs, clears the host IPI state for KVM, increments doorbell stats, demultiplexes IPIs, traces exit, and restores IRQ regs.
- On non-SMP builds it only prints a warning because receiving a doorbell is unexpected.

## Dependencies
- Depends on SMP, interrupt, KVM PowerPC, and trace infrastructure headers.

## Integration points
- Wired into the low-level interrupt vectoring/dispatch code for processor control facility doorbells.
- Supports both native SMP IPIs and virtualization interaction via `kvmppc_clear_host_ipi()`.

## Risks
- Memory ordering is critical; `ppc_msgsync()` and the relaxed demux contract assume prior barriers have already been enforced.
- The handler must preserve IRQ register state correctly because it runs in low-level interrupt context.

## Test/build signals
- Build signal varies with `CONFIG_SMP`, producing either the real handler or the warning stub.
- Runtime signals are correct IPI delivery, incrementing doorbell IRQ stats, and absence of stuck host IPIs under KVM.
