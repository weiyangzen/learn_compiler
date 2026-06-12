# Research: sources/linux/drivers/pci/pci-sysfs.c

## Purpose

`pci-sysfs.c` publishes the PCI core's user-visible sysfs surface for PCI devices and PCI buses. It exposes stable text attributes for identity, resources, IRQs, CPU locality, link status, power state, reset controls, hotplug-like removal/rescan controls, NUMA override, MSI enable policy, D3cold policy, and bridge-specific metadata. It also creates binary sysfs files for configuration space, ROM access, legacy bus I/O/memory windows, and per-BAR resource mappings.

The file is mostly glue between the device model/sysfs framework and the lower PCI core. It validates user input, applies permission and lockdown checks where raw hardware access is involved, pins runtime PM state when config space must be accessible, and delegates real PCI operations to helpers such as `pci_enable_device()`, `pci_reset_function()`, `pci_resize_resource()`, `pci_rescan_bus()`, and `pci_try_reset_bridge()`.

## Important APIs/data structures

- `pci_dev_groups[]`, `pci_dev_attr_groups[]`, `pci_bus_groups[]`, and `pcibus_groups[]` are the exported attribute group arrays consumed by PCI device and bus registration paths.
- `pci_create_sysfs_dev_files()` and `pci_remove_sysfs_dev_files()` manage dynamic per-device binary resource files after late sysfs initialization.
- `pci_create_legacy_files()` and `pci_remove_legacy_files()` manage optional per-bus `legacy_io` and `legacy_mem` binary files when `HAVE_PCI_LEGACY` is enabled.
- `struct device_attribute` instances created via `DEVICE_ATTR_*` implement normal text sysfs files such as `vendor`, `device`, `resource`, `enable`, `msi_bus`, `reset`, `reset_method`, and `resourceN_resize`.
- `struct bin_attribute` instances implement binary files: `config`, `rom`, dynamically allocated `resourceN`/`resourceN_wc`, and optional `legacy_io`/`legacy_mem`.
- `sysfs_initialized` gates dynamic file creation. Before `late_initcall(pci_sysfs_init)`, dynamic resource and legacy files are not created.
- `pdev->res_attr[]` and `pdev->res_attr_wc[]` own dynamically allocated BAR bin attributes and are cleared via `pci_remove_resource_files()`.
- `pdev->reset_methods[]` is the ordered reset-method list shown and modified by `reset_method`; names are looked up in `pci_reset_fn_methods[]`.

## Control flow

Static sysfs attributes are organized into groups near the end of the file. Visibility callbacks decide whether optional files appear:

- `pci_dev_attrs_are_visible()` exposes `boot_vga` only for VGA devices and `serial_number` only when `pci_get_dsn()` returns a DSN.
- `pci_dev_hp_attrs_are_visible()` hides `remove` and per-device `rescan` for virtual functions.
- `pci_bridge_attrs_are_visible()` exposes bridge attributes only for bridge devices.
- `pcie_dev_attrs_are_visible()` exposes link-speed and link-width attributes only for PCIe devices.
- `pci_dev_reset_attr_is_visible()` exposes `reset` and `reset_method` only when `pci_reset_supported()` is true.
- `resource_resize_is_visible()` exposes `resourceN_resize` only when the corresponding BAR has resizable BAR state.

The text attribute handlers are direct show/store adapters. Identity and state attributes read cached `struct pci_dev` fields; config-space-derived attributes such as current link speed/width and bridge bus numbers wrap reads in `pci_config_pm_runtime_get()`/`pci_config_pm_runtime_put()` to make config space safe when a device might be in D3cold. Store paths parse with `kstrtoul()` or `kstrtoint()`, check administrative capability for risky operations, and call into PCI core operations.

Raw config access is handled by `pci_read_config()` and `pci_write_config()`. Reads are limited to 64 bytes for unprivileged users, or to 128 bytes for CardBus, while privileged users may read the full `dev->cfg_size`. Writes require passing `security_locked_down(LOCKDOWN_PCI_ACCESS)`, warn and taint if they hit kernel-exclusive config offsets, and perform byte/word/dword accesses according to alignment.

BAR resource files are created dynamically by `pci_create_resource_files()`. For each non-empty standard BAR, `pci_create_attr()` allocates a `bin_attribute`, names it `resourceN` or `resourceN_wc`, sets read/write handlers for I/O BARs, sets `mmap` for mappable resources, assigns `iomem_get_mapping` and a fixed-size llseek override when mmap is supported, and stores the allocated attribute back into `pdev`. Failures unwind through `pci_remove_resource_files()`.

ROM access is split into an enable latch and a read path. `pci_write_rom()` sets `pdev->rom_attr_enabled` unless userspace writes the exact disable value. `pci_read_rom()` refuses reads unless enabled, maps the ROM with `pci_map_rom()`, bounds the read by the ROM size, copies from I/O memory, and unmaps with `pci_unmap_rom()`.

Reset control has two sysfs layers. `reset` accepts only `1`, runtime-resumes the device, calls `pci_reset_function()`, then releases runtime PM. `reset_method` displays the ordered reset names in `pdev->reset_methods[]`; writes accept an empty string to disable all reset methods, `default` to call `pci_init_reset_methods()`, or a space-separated list of supported method names verified by probing each method before replacing the current list.

Resizable BAR control is implemented by generated `resource0_resize` through `resource5_resize` handlers. Stores reject devices with a bound driver or active VFs, temporarily disable memory decoding, remove existing resource files, call `pci_resize_resource()`, reassign unassigned bus resources, recreate resource files, restore the command register, and drop the runtime PM reference.

The late init path sets `sysfs_initialized`, iterates all existing devices to create dynamic resource files, then iterates all buses to create legacy files. Later hot-added devices use `pci_create_sysfs_dev_files()` from device-add paths.

## Dependencies

This file depends on the Linux device model and sysfs APIs (`struct device_attribute`, `struct attribute_group`, `struct bin_attribute`, `device_create_bin_file()`, `sysfs_create_bin_file()`, `sysfs_emit()`), PCI core types and helpers (`struct pci_dev`, `struct pci_bus`, config accessors, resource helpers, reset helpers, rescan/remove helpers), runtime PM (`pm_runtime_*`), security lockdown (`security_locked_down()`), capabilities (`capable(CAP_SYS_ADMIN)`), CPU topology masks, VGA arbitration, aperture conflict removal, MSI state, OF device nodes, and architecture hooks for legacy and mmap support.

Conditional dependencies shape the exported surface: `CONFIG_NUMA` adds `numa_node`, `CONFIG_PM && CONFIG_ACPI` adds `d3cold_allowed`, `CONFIG_OF` adds `devspec`, `HAVE_PCI_LEGACY` adds legacy bus files, and mmap support depends on `HAVE_PCI_MMAP` or `ARCH_GENERIC_PCI_MMAP_RESOURCE`.

## Integration points

- PCI device registration consumes `pci_dev_groups[]` for baseline device attributes and `pci_dev_attr_groups[]` for optional feature groups.
- PCI bus registration consumes `pci_bus_groups[]` and `pcibus_groups[]`.
- Hotplug, enumeration, and removal paths call `pci_create_sysfs_dev_files()`, `pci_remove_sysfs_dev_files()`, `pci_create_legacy_files()`, and `pci_remove_legacy_files()`.
- User writes to `enable`, `remove`, `rescan`, `reset`, `reset_subordinate`, `msi_bus`, `d3cold_allowed`, `numa_node`, `reset_method`, and `resourceN_resize` become control-plane entry points into the PCI core.
- The `config`, `resourceN`, and `rom` binary attributes integrate with userspace tools that inspect or manipulate PCI devices through sysfs.
- The file coordinates with reset method definitions from the PCI core through `pci_reset_fn_methods[]` and with VPD, SMBIOS, ACPI, AER, ASPM, DOE, TSM, and SR-IOV sysfs groups declared elsewhere.

## Risks

- Raw config and resource access can destabilize hardware; the code limits unprivileged config reads, uses lockdown checks for writes and mmaps, and uses restrictive file modes, but privileged users can still cause device or system failures.
- Store paths that affect enumeration or reset (`remove`, `rescan`, `reset`, `reset_subordinate`, `resourceN_resize`) interact with live devices and require careful locking. Several paths rely on `device_lock()`, rescan/remove locking, runtime PM references, or self-removing sysfs attributes.
- `reset_method_store()` can disable all reset methods or deprioritize device-specific reset; it validates method support before replacement but intentionally allows administrators to change reset ordering.
- BAR resize temporarily removes sysfs resource files and disables memory decoding. Failure to recreate resource files is only warned, leaving a possible observability gap after resize.
- Legacy and resource binary attributes allocate per-device or per-bus metadata with `GFP_ATOMIC`; allocation failures degrade sysfs exposure but do not always fail device registration.
- Visibility checks that read config-derived state, such as DSN availability, assume the device can be queried safely at sysfs registration time.

## Test/build signals

- Build coverage depends on compiling PCI with combinations of `CONFIG_PCI`, `CONFIG_PCI_MSI`, `CONFIG_NUMA`, `CONFIG_PM`, `CONFIG_ACPI`, `CONFIG_OF`, `HAVE_PCI_LEGACY`, and PCI mmap support enabled or disabled.
- Useful static checks include verifying that every attribute group terminates with `NULL`, dynamic `bin_attribute` allocations are freed in all unwind paths, and store handlers return either a negative errno or `count`.
- Runtime smoke signals include presence of expected files under `/sys/bus/pci/devices/...`, correct `config` size reporting for conventional versus extended config space, successful creation/removal of `resourceN` files for populated BARs, and absence of warnings during hotplug remove/rescan and function reset.
- Security-sensitive tests should verify lockdown denial for config writes and resource mmaps, CAP_SYS_ADMIN enforcement for high-risk controls, and bounded unprivileged config reads.
- PM-sensitive tests should exercise link-status reads and bridge bus-number reads for runtime-suspended devices, especially devices entering D3cold, to confirm `pci_config_pm_runtime_get()`/`put()` bracketing works.
