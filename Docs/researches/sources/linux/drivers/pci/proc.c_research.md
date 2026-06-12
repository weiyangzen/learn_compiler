# Research: sources/linux/drivers/pci/proc.c

## Purpose

This file implements the legacy procfs interface for PCI. It creates `/proc/bus/pci`, per-bus directories, per-device config-space files, and `/proc/bus/pci/devices`, allowing userspace to read PCI configuration, perform restricted writes/ioctls, and optionally mmap PCI BARs on architectures that support it.

## Important APIs and Data Structures

- `proc_bus_pci_ops` defines file operations for per-device proc entries.
- `proc_bus_pci_read()` and `proc_bus_pci_write()` provide config-space access with byte/word/dword alignment handling.
- `proc_bus_pci_ioctl()` handles `PCIIOC_CONTROLLER`, mmap address-space selection, and write-combine control.
- `struct pci_filp_private` stores mmap state and write-combine preference when `HAVE_PCI_MMAP` is enabled.
- `pci_proc_attach_device()`, `pci_proc_detach_device()`, and `pci_proc_detach_bus()` manage proc entries for PCI devices and buses.
- `pci_proc_init()` creates the proc hierarchy during `device_initcall`.

## Control Flow

Reads choose an accessible config-space size based on privilege: `CAP_SYS_ADMIN` can read the whole device config space, CardBus users get 128 bytes, and other unprivileged users get 64 bytes. The read path validates user memory, powers the device for config access, reads leading unaligned bytes, then words, DWORDs, trailing words, and bytes, converting multi-byte values to little endian.

Writes are gated by kernel lockdown policy, bounded to the device config size, and follow the same alignment pattern in reverse with little-endian decoding. Ioctls are also lockdown-gated. Mmap, when compiled, requires `CAP_SYS_RAWIO`, rejects lockdown and non-mappable BARs, verifies the requested VMA fits a real BAR, enforces write-combine only on prefetchable memory, rejects exclusive iomem, adjusts `vm_pgoff`, and delegates to `pci_mmap_resource_range()`.

The `/proc/bus/pci/devices` file is backed by a seq_file iterator over `for_each_pci_dev()`, printing bus/devfn, vendor/device IDs, IRQ, resource starts with flags, resource sizes, and bound driver name.

## Dependencies

The implementation depends on procfs, seq_file, Linux capabilities, security lockdown hooks, user-copy helpers, PCI user config accessors, runtime PM config helpers, resource-to-user address translation, and architecture PCI mmap support. It includes internal PCI declarations from `pci.h`.

## Integration Points

PCI core calls attach/detach helpers as devices and buses appear and disappear. Runtime PM integration wraps config reads and writes through `pci_config_pm_runtime_get()` and `pci_config_pm_runtime_put()`. Security integration uses `security_locked_down(LOCKDOWN_PCI_ACCESS)` for writes and ioctls, with extra raw I/O capability checks for mmap.

## Risks

This interface exposes low-level config-space access, so capability checks and lockdown gating are critical. The read path intentionally limits unprivileged reads because some devices lock up on undefined config-space offsets. Write and mmap behavior depends on architecture support and BAR metadata being accurate. Proc entry lifetime must track PCI device lifetime to avoid stale `pde_data()` pointers.

## Test and Build Signals

Build signals include procfs and PCI support, plus optional `HAVE_PCI_MMAP`, `CONFIG_COMPAT`, and architecture unmapped-area hooks. Runtime signals are creation of `/proc/bus/pci/devices` and per-device files such as `/proc/bus/pci/0000:00/1f.0` or domainless bus names depending on `pci_proc_domain()`. Tests should cover privileged and unprivileged reads, lockdown-denied writes/ioctls, mmap fit checks, device detach cleanup, and seq_file output compatibility.
