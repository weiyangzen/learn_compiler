# Research: sources/linux/drivers/pci/tsm.c

## Purpose
This file integrates PCI devices with platform TEE Security Manager (TSM) objects for PCIe TDISP/TEE security flows. It manages DSM discovery, link security contexts, TDI bind/unbind for KVM private memory use, guest request forwarding, sysfs connect/disconnect state, and DOE transfers.

## Important APIs and Data Structures
- `pci_tsm_rwsem` serializes PCI TSM init/exit and TSM device registration/unregistration.
- `pci_tsm_link_count` and `pci_tsm_devsec_count` track registered TSM capability classes.
- `struct pci_tsm`, `struct pci_tsm_pf0`, and `struct pci_tdi` are initialized through exported constructors.
- Sysfs attributes include `tsm/connect`, `tsm/disconnect`, `tsm/bound`, `tsm/dsm`, and `authenticated`.
- Exported APIs include `pci_tsm_bind()`, `pci_tsm_unbind()`, `pci_tsm_guest_req()`, constructors/destructors, `pci_tsm_register()`, `pci_tsm_unregister()`, and `pci_tsm_doe_transfer()`.

## Control Flow
TSM registration validates that a `tsm_dev` implements exactly one of link or device-security operations, increments counts, and updates sysfs visibility. A PF0 DSM can be connected through sysfs by writing a `tsmN` name. `pci_tsm_connect()` probes the DSM, takes the PF0 lock, calls provider `connect()`, then probes dependent PFs, VFs, or downstream devices when TEE is present.

Bind/unbind paths take the read semaphore, lock the PF0 context, call provider bind/unbind methods, and store or clear `tsm->tdi`. Guest requests validate the request scope, require a bound TDI, and forward buffers to the provider. Disconnect and destroy paths unbind dependents in reverse order, remove TSM contexts, update sysfs groups, and call provider disconnect/remove hooks.

## Dependencies
The file depends on PCI core traversal and SR-IOV helpers, `linux/tsm.h`, `linux/pci-tsm.h`, DOE mailbox APIs, xarray-backed TSM device lookup, sysfs group visibility helpers, KVM type declarations, and provider-supplied `pci_tsm_ops`.

## Integration Points
TSM providers call registration and constructor APIs. PCI device init/destroy paths call `pci_tsm_init()` and `pci_tsm_destroy()`. VFIO/KVM-style consumers bind devices as TDIs and forward guest requests through `pci_tsm_guest_req()`. Userspace controls DSM connection through PCI device sysfs.

## Risks
Security state transitions are concurrency-sensitive: sysfs connect/disconnect, device removal, TSM unregister, SR-IOV changes, and guest requests all share state. The provider callbacks determine actual TDISP security semantics, so PCI core must enforce lifetime and locking but cannot validate all policy. DSM discovery assumes PF0 or upstream-port lifetime dominates managed functions. DOE transfer is only valid for PF0 DSM devices with a CMA mailbox.

## Test/Build Signals
Build requires the PCI TSM support headers and TSM core. Runtime signals include visible/hideable `tsm/` sysfs groups when a TSM registers, successful `connect` to `tsmN`, `authenticated` mirroring connect state, `bound` showing the TSM device after bind, guest requests returning provider results, and clean teardown on TSM unregister or PCI removal.
