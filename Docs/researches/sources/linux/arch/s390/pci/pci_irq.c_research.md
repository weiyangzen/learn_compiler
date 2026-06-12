# Research: sources/linux/arch/s390/pci/pci_irq.c

## Purpose
Implements zPCI MSI delivery on s390, including floating versus CPU-directed adapter interrupts,
IRQ-domain allocation, and fallback dispatch logic.

## Important APIs/Data Structures
Key state includes `irq_delivery`, the summary bit vector `zpci_sbv`, the interrupt vectors
`zpci_ibv`, and the `struct airq_struct zpci_airq`. Important routines are `zpci_set_irq()`,
`zpci_msi_prepare()`, `zpci_msi_domain_alloc()`, `zpci_create_parent_msi_domain()`,
`zpci_handle_cpu_local_irq()`, `zpci_handle_fallback_irq()`, `zpci_irq_init()`, and
`zpci_irq_exit()`.

## Control Flow
Initialization picks directed delivery when firmware supports it unless forced back to floating
mode, registers the adapter-interrupt handler, allocates the required bit vectors, and enables
summary IRQs. Per-device setup allocates a span of bits, registers the function with firmware, fills
MSI domain entries with encoded `devfn` plus `msi_index`, and later frees those mappings on
teardown; runtime dispatch scans summary vectors and feeds `generic_handle_domain_irq()`.

## Dependencies
Depends on the Linux IRQ/MSI stack, s390 adapter interrupt infrastructure, TPI/ISC control, and
generic PCI device metadata. It also relies on lower-level instruction wrappers such as
`zpci_set_irq_ctrl()` and `zpci_mod_fc()` plus bus-owned MSI parent domains.

## Integration Points
This file is the MSI integration layer for the entire zPCI stack: bus creation calls it to create
domains, device setup uses it for vector programming, and interrupt delivery eventually lands in
generic Linux IRQ handlers. It also implements `arch_restore_msi_irqs()` so resumed devices re-
register their adapter interrupts.

## Risks
The main risks are allocation and cleanup symmetry across the two delivery modes, affinity semantics
in floating mode, and the correctness of the fallback path when directed delivery reports a floating
interrupt. Because the implementation stores both hwirq data and domain pointers in bit vectors,
stale entries could misroute interrupts long after the original device state changed.

## Test/Build Signals
Build signals are the `__init` setup/exit functions, the MSI parent ops structure, and the IRQ-
domain callbacks. There are no dedicated tests here; practical validation comes from successful MSI
allocation, affinity changes, suspend/resume, and real interrupt delivery.
