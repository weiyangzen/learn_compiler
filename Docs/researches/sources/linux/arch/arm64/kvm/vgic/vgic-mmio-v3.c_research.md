# Research: sources/linux/arch/arm64/kvm/vgic/vgic-mmio-v3.c

## Purpose
This file defines the VGICv3 MMIO model for distributor and redistributor blocks, including LPI-related registers, redistributor-region registration, SGI dispatch helpers, and userspace-visible register validation. It is the MMIO-side counterpart to the runtime v3/v4 ITS backend.

## Important APIs/data structures
The core structures are `vgic_v3_dist_registers[]` and `vgic_v3_rd_registers[]`, which describe the distributor and redistributor windows. The `REGISTER_DESC_WITH_BITS_PER_IRQ_SHARED` macro splits shared IRQ banks so private IRQs are handled in redistributors while SPIs stay in the distributor.

Important APIs include:
- Capability helpers: `vgic_has_its()`, `vgic_supports_direct_msis()`, `system_supports_direct_sgis()`, `vgic_supports_direct_sgis()`
- LPI state: `vgic_lpis_enabled()`, `vgic_mmio_write_v3r_ctlr()`, `vgic_mmio_write_propbase()`, `vgic_mmio_write_pendbase()`, `vgic_mmio_write_invlpi()`, `vgic_mmio_write_invall()`
- Redistributor wiring: `vgic_register_redist_iodev()`, `vgic_unregister_redist_iodev()`, `vgic_v3_set_redist_base()`
- Userspace helpers: `vgic_v3_has_attr_regs()`, `vgic_v3_dist_uaccess()`, `vgic_v3_redist_uaccess()`, `vgic_v3_line_level_info_uaccess()`
- SGI injection: `vgic_v3_dispatch_sgi()`

## Control flow
MMIO access follows the shared dispatcher but the semantics here are more involved than v2:
1. Distributor control writes toggle enablement, ARE/DS-visible behavior, and optional direct SGI mode (`nASSGIreq`), potentially reconfiguring GICv4.1 virtual SGIs.
2. Redistributor control writes enable or disable LPIs, synchronizing pending tables and invalidating ITS caches as needed.
3. BASER register writes sanitize shareability/cacheability and enforce architectural restrictions before updating stored guest state.
4. `INVLPIR` and `INVALLR` become calls into the ITS invalidation path while marking the redistributor synchronizer busy.

Redistributor-region registration is also controlled here: base addresses are validated, regions allocated and indexed, then per-vCPU iodevs are registered onto the KVM MMIO bus.

## Dependencies
This file depends on shared MMIO helpers from `vgic-mmio.c`, ITS support from `vgic-its.c`, v4 direct-injection support from `vgic-v4.c`, and redistributor-region management helpers from `vgic-v3.c`. It also uses KVM memslot visibility and MMIO registration services.

## Integration points
`vgic-kvm-device.c` uses the register validation and uaccess helpers for KVM device attributes. `vgic-v3.c` relies on this file for distributor/redistributor iodev setup and address validation. ITS code consumes the `propbaser`/`pendbaser`/invalidate behavior exposed here, and system register SGI traps call `vgic_v3_dispatch_sgi()`.

## Risks
LPI enable/disable and pending-table synchronization are concurrency-sensitive because guest memory, ITS caches, and software IRQ state must stay aligned. Direct SGI capability is another subtle area: the file deliberately exposes and gates `nASSGIcap` and `nASSGIreq` based on host support and VM configuration, so partial configuration can leave the VM in a mixed software/hardware injection mode.

## Test/build signals
Signals include successful registration of distributor and redistributor MMIO windows, correct KVM device register probing for dist/redist/sysregs, and working LPI enable/save/restore flows. The file also carries strong runtime signals through SGI dispatch and ITS invalidation behavior, though it contains no local tests.
