# Research: sources/linux/arch/riscv/kvm/aia_aplic.c

## Purpose
Implements the in-kernel emulated APLIC for RISC-V KVM AIA support, including IRQ state tracking, MMIO register emulation, and MSI injection into guest IMSICs.

## Important APIs/Data Structures
- `struct aplic_irq`: per-source lock, `sourcecfg`, state bits, and `target`.
- `struct aplic`: global device state including `kvm_io_device`, `domaincfg`, `genmsi`, IRQ count, and source array.
- Injection path: `kvm_riscv_aia_aplic_inject()`.
- MMIO helpers: `aplic_mmio_read_offset()` and `aplic_mmio_write_offset()`.
- Lifecycle: `kvm_riscv_aia_aplic_init()`, `cleanup()`, and attribute wrappers.

## Control Flow
- Per-source helpers read/write configuration, pending, enable, input, and target state under raw spinlocks.
- External IRQ level changes enter through `kvm_riscv_aia_aplic_inject()`, which updates pending/input state based on source mode and injects MSI if the domain and source are enabled.
- MMIO writes mutate APLIC registers, then call `aplic_update_irq_range()` to convert newly enabled-and-pending sources into MSI deliveries.
- Init allocates source state, registers a MMIO device on the KVM MMIO bus, and installs default IRQ routing.

## Dependencies
- Depends on KVM I/O bus infrastructure and generic RISC-V APLIC register definitions.
- Injects guest interrupts via `kvm_riscv_aia_inject_msi_by_id()` from `aia_device.c`.

## Integration Points
- `aia_device.c` uses this file to back AIA source configuration and IRQ injection.
- Guest MMIO accesses to the configured APLIC GPA range are serviced here through `kvm_io_bus_*`.

## Risks
- Edge/level semantics are encoded manually and are easy to get wrong, especially around inverted low/falling modes.
- The file mixes lock-protected source state with unlocked global `domaincfg`/`genmsi`, so ordering assumptions matter.
- MMIO emulation always calls `aplic_update_irq_range()` after writes, which is simple but may be expensive for large source counts.

## Test/Build Signals
- Initialization fails loudly if allocation, MMIO registration, or default IRQ routing setup fails.
- Functional validation depends on guest-visible MMIO behavior and correct MSI delivery into IMSIC-backed VCPUs.
