# Research: sources/linux/drivers/irqchip/irq-riscv-imsic-state.h

## Purpose
This private header defines the IMSIC state structures and cross-file interfaces used by early interrupt handling, platform MSI domain registration, and vector state management.

## Important APIs/data structures
- `IMSIC_IPI_ID` and `IMSIC_NR_IPI` reserve local interrupt identity 1 for IPI muxing.
- `struct imsic_vector` stores CPU, local interrupt ID, Linux IRQ, enable state, and affinity-move links.
- `struct imsic_local_priv` holds per-CPU lock, dirty bitmap, optional sync timer, and vector table.
- `struct imsic_priv` stores firmware node, global config, per-CPU local state, IRQ matrix allocator, and base MSI domain.

## Control flow
The header has no runtime control flow, but it defines inline helpers for enabling/disabling local IDs and reading vector move state. C files implement the declared functions for setup, online/offline transitions, vector allocation, synchronization, and debug output.

## Dependencies
The header depends on public RISC-V IMSIC configuration types, IRQ domains, fwnode handles, timers, cpumasks through included users, and `struct seq_file` declarations from including C files.

## Integration points
Early IMSIC code uses `imsic_state_online()`, `imsic_state_offline()`, IPI constants, and local delivery helpers. Platform MSI code uses vector allocation and debug helpers. The state implementation provides the global `imsic` pointer and `imsic_noipi` flag declared here.

## Risks
This header exposes mutable internals across three files; layout changes must preserve assumptions in early handler, platform domain, and allocator code. `imsic_vector_get_move()` returns `move_prev`, so callers must understand move direction semantics.

## Test/build signals
Build signals are clean compilation of all IMSIC translation units with SMP and non-SMP variants. Runtime coverage comes from IPI setup, vector allocation/free, CPU hotplug online/offline, and debug output using the declared interfaces.
