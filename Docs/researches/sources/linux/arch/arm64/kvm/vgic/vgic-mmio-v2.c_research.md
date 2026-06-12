# Research: sources/linux/arch/arm64/kvm/vgic/vgic-mmio-v2.c

## Purpose
This file defines the guest-visible MMIO register map for VGICv2 and the userspace register-access ABI for v2 distributor and CPU-interface state. It translates architected GICv2 register semantics into generic VGIC state helpers and small v2-specific policy routines.

## Important APIs/data structures
The substantive data structures are the static register tables:
- `vgic_v2_dist_registers[]` for distributor registers
- `vgic_v2_cpu_registers[]` for virtual CPU-interface registers

Important helpers include:
- `vgic_mmio_read_v2_misc()` / `vgic_mmio_write_v2_misc()` for `GIC_DIST_CTRL`, `CTR`, and `IIDR`
- `vgic_mmio_write_sgir()` for SGI generation
- `vgic_mmio_read_target()` / `vgic_mmio_write_target()` for `ITARGETSR`
- `vgic_mmio_read_vcpuif()` / `vgic_mmio_write_vcpuif()` for VMCR-derived CPU interface state
- `vgic_mmio_write_dir()` for deactivation through `GIC_CPU_DEACTIVATE`

Userspace-facing entrypoints are `vgic_v2_has_attr_regs()`, `vgic_v2_cpuif_uaccess()`, and `vgic_v2_dist_uaccess()`.

## Control flow
Guest MMIO access arrives through the common MMIO engine, which consults the v2 tables defined here. Most per-IRQ register banks delegate to shared helpers in `vgic-mmio.c`. V2-only behavior is concentrated in a few places:
1. `GICD_IIDR` userspace writes toggle whether interrupt groups become user-writable, preserving migration compatibility with older userspace.
2. `GICD_SGIR` decodes target list and routing mode, then sets pending SGIs on selected vCPUs.
3. CPU-interface registers map to/from the abstract `struct vgic_vmcr`, allowing the same userspace ABI to work whether the underlying hardware path is native v2 or v3-compatible.

## Dependencies
This file depends on the generic helpers in `vgic-mmio.c`, VMCR accessors and deactivation logic in `vgic-v2.c` and `vgic-v3.c`, and KVM/VGIC definitions in `vgic.h` and `arm_vgic.h`. It also relies on `kvm_vgic_global_state.type` to choose the correct DIR backend.

## Integration points
`vgic-kvm-device.c` uses `vgic_v2_has_attr_regs()` and the `*_uaccess()` helpers for KVM device attribute handling. `vgic-v2.c` installs the MMIO iodevs using `vgic_v2_init_dist_iodev()` and `vgic_v2_init_cpuif_iodev()`. The shared MMIO dispatcher in `vgic-mmio.c` executes the tables defined here.

## Risks
V2 SGIs are architecturally awkward because source-vCPU state is only partially visible, so pending and active restoration is lossy. The `IIDR` revision compatibility behavior is another risk area: it intentionally changes group writability based on userspace behavior, which is correct for migration compatibility but easy to misread as simple identification logic.

## Test/build signals
This file’s build signal is successful compilation and registration of v2 MMIO regions. Runtime signals include correct KVM device register access for distributor/CPU registers, SGI delivery through `GICD_SGIR`, and stable migration behavior when userspace reads or writes `GICD_IIDR`.
