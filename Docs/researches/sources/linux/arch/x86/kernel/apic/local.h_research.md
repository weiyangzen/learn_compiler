# Research: sources/linux/arch/x86/kernel/apic/local.h

## Purpose
`local.h` is the private APIC-subdirectory header. It declares shared helper functions used across the APIC driver files and provides small inline primitives for ICR encoding and x2APIC destination writes.

## Important APIs/data structures
- x2APIC declarations: `x2apic_get_apic_id()`, `x2apic_send_IPI_all*()`, `x2apic_max_apicid`.
- Static key declaration: `apic_use_ipi_shorthand`.
- Inline helper `__prepare_ICR(shortcut, vector, dest)` builds the APIC ICR low word, including NMI vs fixed delivery.
- Inline helper `__x2apic_send_IPI_dest()` writes an x2APIC IPI through `native_x2apic_icr_write()`.
- Prototypes for shared logical/physical IPI helpers and APIC-ICR wait functions.

## Control flow
- This file contains no top-level runtime flow; it exists to standardize common helper signatures and inline instruction sequences used by multiple `.c` files.
- `__prepare_ICR()` is central because many send paths feed their vector and destination-mode decisions through it.

## Dependencies
- Pulls in `asm/irq_vectors.h` and `asm/apic.h` for vector constants, APIC delivery-mode flags, and hardware write helpers.
- Depends on `struct cpumask` declarations provided transitively via included headers/users.

## Integration points
- Included by every APIC implementation file in this subset.
- The inline helpers are used by `ipi.c`, `x2apic_phys.c`, `x2apic_cluster.c`, and `x2apic_savic.c`.

## Risks
- Because it is private shared glue, any signature change here ripples across most APIC backends.
- `__prepare_ICR()` encodes special NMI handling inline; incorrect changes would affect every sender that reuses it.

## Test/build signals
- Compile-time only header; validation comes from successful builds of all APIC translation units.
- `CONFIG_X86_X2APIC` gates the inline x2APIC send helper.
