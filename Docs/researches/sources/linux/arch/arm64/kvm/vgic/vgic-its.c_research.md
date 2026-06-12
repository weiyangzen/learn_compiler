# Research: sources/linux/arch/arm64/kvm/vgic/vgic-its.c

## Purpose
This file implements the virtual GICv3 ITS for KVM: LPI allocation, device/collection/ITE bookkeeping, MSI-to-LPI translation, ITS MMIO register emulation, command-buffer execution, table save/restore for migration, and KVM device API plumbing for ITS instances.

## Important APIs/data structures
Core data structures include:
- `struct vgic_its_abi`, which defines guest table-entry sizes and save/restore callbacks
- Internal ITS objects such as `its_device`, `its_collection`, and `its_ite`
- The per-VM LPI store in `kvm->arch.vgic.lpi_xa`

Key APIs include:
- LPI lifecycle: `vgic_add_lpi()`, `update_lpi_config()`, `update_affinity()`, `update_affinity_ite()`
- MSI injection: `vgic_msi_to_its()`, `vgic_its_resolve_lpi()`, `vgic_its_inject_cached_translation()`, `vgic_its_inject_msi()`
- Cache management: `vgic_its_invalidate_cache()`, `vgic_its_invalidate_all_caches()`
- Command processing: `vgic_its_process_commands()` and command handlers such as `vgic_its_cmd_handle_mapd()`, `..._mapi()`, `..._movi()`, `..._discard()`
- MMIO register handling: `its_registers[]`, `vgic_mmio_write_its_ctlr()`, `..._cbaser()`, `..._baser()`, `..._cwriter()`
- Table migration: `vgic_its_save_device_tables()`, `vgic_its_restore_device_tables()`, `vgic_its_save_collection_table()`, `vgic_its_restore_collection_table()`
- KVM device ops: `vgic_its_create()`, `vgic_its_destroy()`, `vgic_its_set_attr()`, `vgic_its_get_attr()`, `kvm_vgic_register_its_device()`

## Control flow
The file has three dominant flows.

MSI delivery:
1. An MSI arrives with doorbell address, DeviceID, and EventID.
2. The fast path checks the translation cache for an already resolved non-hardware LPI.
3. On miss, the code resolves the ITS instance from the doorbell GPA, locks the ITS, walks device and ITE state, and returns the target `vgic_irq`.
4. The resolved LPI is either queued in software or injected directly through the irqchip if already upgraded to hardware VLPI mode.

ITS command execution:
1. Guest writes `CWRITER`; the code validates the offset under `cmd_lock`.
2. `vgic_its_process_commands()` streams 32-byte commands from guest RAM between `CREADR` and `CWRITER`.
3. Each command mutates device, collection, ITE, and LPI state, often invalidating the translation cache or updating GICv4 mappings.

Migration/state persistence:
1. Save walks internal device and collection lists, serializing DTE/ITE/CTE entries back into guest RAM according to the active ABI.
2. Restore scans guest tables, validates addresses/IDs, rebuilds device and collection lists, recreates ITEs, and reattaches or allocates LPIs.

## Dependencies
This file depends on VGICv3 LPI state from `vgic-mmio-v3.c` and `vgic-v3.c`, common MMIO helpers from `vgic-mmio.c`, direct injection support from `vgic-v4.c`, KVM MMIO and guest-memory access helpers, xarray infrastructure, and Linux list/sort primitives.

## Integration points
The v3 MMIO layer calls ITS invalidation helpers when LPIs are enabled or invalidated. VFIO and irq-routing code interact through MSI injection and GICv4 forwarding paths. `vgic-kvm-device.c` registers this as a separate KVM device model. Userspace migration uses the KVM ITS control and register groups implemented here.

## Risks
This is the densest state-management file in the subset. Risks include guest-memory table corruption, concurrency between ITS command execution and migration save/restore, stale translation-cache references, and subtle GICv4 interactions where an LPI may be software-backed or hardware-backed depending on external forwarding. The code also deliberately tolerates some architecturally unpredictable guest behavior by ignoring or partially processing invalid commands, which is pragmatic but can hide guest bugs.

## Test/build signals
Build signals include successful ITS KVM device registration and linkage against MMIO, v3, and v4 backends. Runtime signals include valid doorbell MMIO registration, successful MSI injection, command-buffer processing, and round-trippable table save/restore. The `kvm_arch_allow_write_without_running_vcpu()` hook is an additional migration-related integration signal. No local tests are defined in this file.
