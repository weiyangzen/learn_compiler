# Research: sources/linux/arch/arm64/kvm/vgic/vgic-mmio.h

## Purpose
This header defines the shared MMIO register-description contract used by the VGIC distributor, CPU interface, redistributor, and ITS emulation layers. It is the schema that lets variant-specific files describe register windows declaratively while routing reads, writes, and userspace state access through common MMIO dispatch code.

## Important APIs/data structures
`struct vgic_register_region` is the central data structure. It records register offset, width/length, per-IRQ bit density, access flags, and callback sets for guest MMIO and userspace access. The unions split normal VGIC callbacks from ITS callbacks.

The `REGISTER_DESC_*` macros build static tables for fixed-length registers and per-IRQ register banks. `VGIC_ADDR_IRQ_MASK` and `VGIC_ADDR_TO_INTID` encode the address-to-IRQ mapping rule shared by group/enable/pending/active/priority/config handlers.

The function declarations expose the shared helpers implemented elsewhere:
- MMIO value conversion: `vgic_data_mmio_bus_to_host()`, `vgic_data_host_to_mmio_bus()`, `extract_bytes()`, `update_64bit_reg()`
- Generic register semantics: `vgic_mmio_read_raz()`, `vgic_mmio_read_rao()`, `vgic_mmio_write_wi()`
- Common IRQ state accessors for group, enable, pending, active, priority, and config
- Userspace register access entrypoints such as `vgic_uaccess()`
- Region lookup with `vgic_find_mmio_region()`

## Control flow
The header itself has no runtime logic, but it shapes runtime flow in three stages:
1. Variant files build static `vgic_register_region` arrays with the macros.
2. The common MMIO dispatcher searches those arrays with `vgic_find_mmio_region()`.
3. The dispatcher invokes the callback pointers declared in `struct vgic_register_region` for guest MMIO or KVM device userspace access.

## Dependencies
This header depends on core KVM/VGIC types such as `struct kvm`, `struct kvm_vcpu`, `struct vgic_io_device`, and `struct vgic_its`, which come from the surrounding VGIC and KVM headers. It also assumes Linux bit helpers like `ilog2()`.

## Integration points
`vgic-mmio.c` consumes almost every declaration here. `vgic-mmio-v2.c`, `vgic-mmio-v3.c`, and `vgic-its.c` instantiate region tables with these macros. Runtime backends like `vgic-v2.c`, `vgic-v3.c`, and `vgic-v5.c` plug in VMCR and state helpers that are reached through the declared interfaces.

## Risks
The register-table scheme is compact but brittle: incorrect `bits_per_irq`, `len`, or access flags can silently misdecode MMIO addresses or allow illegal access sizes. The callback unions also rely on the caller selecting the correct mode; mixing normal VGIC callbacks with ITS callbacks would be type-correct at compile time but wrong at runtime.

## Test/build signals
This file is a compile-time contract rather than a standalone unit. Build health is signaled by successful compilation of all VGIC MMIO backends that include it and by correct registration of distributor/redistributor/ITS iodevs. There are no direct tests in this file.
