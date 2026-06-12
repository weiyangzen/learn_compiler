# Research: sources/linux/arch/riscv/kvm/aia_device.c

## Purpose
Implements the userspace-facing KVM device model for RISC-V AIA configuration, initialization, attribute access, and guest interrupt injection helpers.

## Important APIs/Data Structures
- `struct kvm_device_ops kvm_riscv_aia_device_ops`: exported KVM device interface.
- Attribute handlers: `aia_set_attr()`, `aia_get_attr()`, `aia_has_attr()`.
- Configuration helpers for mode, IDs, sources, group/hart/guest bits, APLIC GPA, and per-VCPU IMSIC GPA.
- `aia_init()`: one-shot irqchip initialization that wires APLIC and all VCPU IMSIC instances together.
- Runtime helpers: `kvm_riscv_vcpu_aia_update/reset/init/deinit()`, `kvm_riscv_aia_inject_msi*()`, `kvm_riscv_aia_inject_irq()`.

## Control Flow
- Device creation refuses duplicate in-kernel irqchips and rejects hosts lacking `SSAIA`.
- Attribute setters validate write timing, copy values from userspace, and route group/type pairs to config, address, APLIC, or IMSIC handlers.
- `aia_init()` validates VM completeness, initializes APLIC first, then walks VCPUs to validate IMSIC addresses, derive a common base PPN, compute hart indices, and initialize per-VCPU IMSIC state.
- Runtime injection helpers route MSI or wired IRQ events to the matching VCPU/APLIC once the AIA irqchip is initialized.

## Dependencies
- Uses KVM core device APIs and userspace copy helpers.
- Delegates APLIC and IMSIC details to the companion listed source files.
- Checks extension availability through `isa.c`.

## Integration Points
- Registered by `aia.c` as the device implementation for `KVM_DEV_TYPE_RISCV_AIA`.
- VCPU run code calls `kvm_riscv_vcpu_aia_update()` before guest entry and reset/deinit helpers during VCPU lifecycle.
- Bridges userspace VMM configuration into the in-kernel AIA subsystem.

## Risks
- Initialization sequencing is strict: misordered VCPU creation, address setup, or source counts return `-EBUSY`/`-EINVAL`.
- Address-derived hart/group/guest encoding must match guest layout exactly or MSI routing breaks silently.
- The file uses VM-wide locks plus per-VCPU mutexes; future changes need to preserve that ordering.

## Test/Build Signals
- Provides the clearest externally visible control surface: `KVM_CREATE_DEVICE` and attribute ioctls either succeed or return explicit errors.
- Entry failures such as missing initialized VS-files are surfaced through later VCPU run paths.
