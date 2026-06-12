# Research: sources/linux/arch/x86/kernel/apic/ipi.c

## Purpose
`ipi.c` implements generic APIC IPI send helpers, broadcast/shorthand policy, and low-level xAPIC ICR programming helpers shared by APIC drivers.

## Important APIs/data structures
- `apic_use_ipi_shorthand`: static key controlling whether broadcast shortcuts are used.
- Command-line control: `apic_ipi_shorthand_off`, `apic_ipi_shorthand()`.
- Broadcast/update helpers: `apic_smt_update()`, `apic_send_IPI_allbutself()`, `native_send_call_func_ipi()`.
- CPU-targeted sends: `native_smp_send_reschedule()`, `native_send_call_func_single_ipi()`, `apic_send_nmi_to_offline_cpu()`.
- Low-level xAPIC wait/send helpers:
  - `apic_mem_wait_icr_idle_timeout()`, `apic_mem_wait_icr_idle()`
  - `__default_send_IPI_shortcut()`
  - `__default_send_IPI_dest_field()`
  - logical/physical single/mask/all helpers.

## Control flow
- `apic_smt_update()` enables shorthand broadcast only when not disabled by command line, more than one CPU is online, and all present CPUs have been booted once.
- Generic SMP helpers dispatch through shorthand if safe; otherwise they fall back to explicit mask-based sends.
- xAPIC send helpers always wait for ICR idle first, with the timeout variant used for NMIs due to panic/kdump hang history.
- Physical-mode and 32-bit logical-mode helpers iterate CPU masks and write ICR2/ICR directly under local IRQ disable.

## Dependencies
- Depends on CPU masks, online/present/booted-once masks, local IRQ helpers, and APIC register accessors from `local.h`/`asm/apic.h`.
- Uses generic vector IDs such as `RESCHEDULE_VECTOR`, `CALL_FUNCTION_VECTOR`, and `NMI_VECTOR`.

## Integration points
- Called by APIC drivers through `struct apic` callback assignments.
- SMP core uses `native_smp_send_reschedule()` and call-function IPI helpers.
- NMI backtrace logic uses `apic_send_nmi_to_offline_cpu()` and mask-send helpers.

## Risks
- Correctness depends on ICR serialization and on not using shorthand broadcasts until every present CPU’s LAPIC state is known-good.
- Explicit loops under IRQ disable can be expensive on large systems, but they preserve correctness where shorthand or logical addressing is unsafe.
- Offline-CPU NMI delivery is guarded because not all APIC drivers support it.

## Test/build signals
- `late_initcall(print_ipi_mode)` prints whether shorthand broadcast is enabled.
- `CONFIG_SMP` and `CONFIG_X86_32` materially change available code paths.
