# Research: sources/linux/arch/mips/kvm/loongson_ipi.c

## Purpose
This file emulates the Loongson-3 virtual IPI MMIO block for KVM guests. It exposes per-node/per-core IPI registers on the KVM MMIO bus and converts guest writes into KVM interrupt injection calls.

## Important APIs/Data Structures
- `loongson_vipi_read()` and `loongson_vipi_write()` implement register-level semantics for the emulated IPI device.
- `kvm_ipi_read()` and `kvm_ipi_write()` wrap those helpers with the `kvm_io_device` interface and locking.
- `kvm_init_loongson_ipi(struct kvm *kvm)` initializes the backing `struct loongson_kvm_ipi` state and registers one MMIO device per node.
- The central state is `struct loongson_kvm_ipi`, which contains a `spinlock`, `kvm` pointer, per-node `ipi_io_device` wrappers, and per-target `ipi_state` records.
- Address decoding derives `node`, `core`, and `id` from the guest physical address, then selects per-target registers like status, enable, set, clear, and mailbox buffer windows.

## Control Flow
- MMIO reads and writes arrive through `kvm_io_device_ops`, are serialized with `spin_lock_irqsave()`, and then dispatched by offset.
- Reads return current `status`, `en`, or buffer contents; writes update enable bits, set or clear status bits, or mutate mailbox buffers.
- A write to `SET` raises a virtual IRQ 6 on the selected target VCPU through `kvm_vcpu_ioctl_interrupt()`.
- A write to `CLEAR` removes bits from `status`; when the result becomes zero, the code deasserts IRQ 6 by sending interrupt `-6`.
- `kvm_init_loongson_ipi()` registers four MMIO windows at `((node_id << 44) + IPI_BASE)` and attaches them to the `KVM_MMIO_BUS` under `slots_lock`.

## Dependencies
- Depends on generic KVM MMIO infrastructure: `struct kvm_io_device`, `kvm_iodevice_init()`, and `kvm_io_bus_register_dev()`.
- Uses interrupt injection through `kvm_vcpu_ioctl_interrupt()`.
- Relies on Loongson-specific device layout conventions encoded as register offset macros.

## Integration Points
- Wired into VM creation from `mips.c` under `CONFIG_CPU_LOONGSON64`.
- Guest MMIO accesses to the Loongson IPI region can be satisfied entirely in-kernel without userspace intervention.
- The IRQ numbers it injects must line up with the Loongson priority mapping installed in `mips.c`.

## Risks
- The code assumes `len` is either 4 or 8 and enforces alignment with `BUG_ON`, so malformed MMIO accesses become fatal rather than being gracefully rejected.
- IRQ injection is driven directly by `status` transitions; if guest software relies on more nuanced enable-bit semantics than this implementation models, behavior may diverge.
- Only four nodes are registered, and target IDs are derived mechanically from high address bits, so nonstandard topologies are not represented here.

## Test/Build Signals
- Successful Loongson64 builds include this file through the Makefile feature gate.
- Runtime signals include guest-visible MMIO register behavior and observable IRQ 6 assertion/deassertion on target VCPUs.
- Unknown register accesses emit `pr_notice()` messages, which are useful when validating device-model coverage.
