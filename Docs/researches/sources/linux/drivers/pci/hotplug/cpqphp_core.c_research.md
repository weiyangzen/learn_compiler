# Research: sources/linux/drivers/pci/hotplug/cpqphp_core.c

## Purpose

This file is the Compaq PCI hotplug driver's module and controller lifecycle core. It probes PCI hotplug-class controllers, validates Compaq/Intel-compatible hardware, maps controller registers and firmware tables, registers hotplug slots, initializes IRQ/event support, and tears down controllers and global state at module exit.

## Important APIs/Data Structures

- Global state: `cpqhp_ctrl_list`, `cpqhp_slot_list[256]`, `cpqhp_routing_table`, `cpqhp_rom_start`, `smbios_table`, `smbios_start`, `power_mode`, and `initialized`.
- `cpqhpc_driver` binds by PCI class `PCI_CLASS_SYSTEM_PCI_HOTPLUG`.
- `cpqhpc_probe()` performs per-controller setup and is the dominant entry point.
- `cpqphp_hotplug_slot_ops` exposes attention, enable, disable, hardware-test, power, attention, latch, and adapter-status operations to the PCI hotplug core.
- `ctrl_slot_setup()` allocates `struct slot` objects, associates SMBIOS Type 9 entries, sets capabilities, and calls `pci_hp_register()`.
- `one_time_init()` initializes shared routing, event thread, ROM mapping, NVRAM setup, SMBIOS discovery, and slot lists.

## Control Flow

Module init sets `cpqhp_debug`, initializes debugfs, and registers the PCI driver. Probe enables the PCI device, rejects non-bridge or unsupported vendor/subsystem combinations, fills controller capability flags based on Compaq or Intel programming models, duplicates the parent `pci_bus`, and runs one-time global initialization.

Probe then reserves and maps BAR0, reads controller speed, maps the first hotplug slot through the PCI IRQ routing table, saves existing PCI config space, discovers available hot-add resources, creates and registers hotplug slot objects, masks/clears interrupts, requests the controller IRQ, enables controller interrupt behavior, links the controller into `cpqhp_ctrl_list`, powers down empty slots unless `power_mode` is enabled, initializes SERR handling, and creates debugfs files.

Hotplug operations resolve a `hotplug_slot` to `struct slot`, locate the matching `pci_func`, and delegate insertion/removal to `cpqhp_process_SI()` or `cpqhp_process_SS()` in `cpqphp_ctrl.c`. Module exit stores NVRAM state, masks interrupts, deregisters slots, frees IRQ/MMIO/resources, stops the event thread, and unmaps ROM/SMBIOS mappings.

## Dependencies

- Private definitions and helpers from `cpqphp.h`.
- Optional NVRAM hooks from `cpqphp_nvram.h`.
- PCI core, PCI hotplug core, IRQ, MMIO, debugfs, and x86 BIOS IRQ routing APIs.
- SMBIOS and Compaq ROM memory ranges accessed through `ioremap()`.

## Integration Points

- Linux PCI hotplug core through `pci_hp_register()`, `pci_hp_deregister()`, and `struct hotplug_slot_ops`.
- PCI driver core through `pci_register_driver()`, class matching, BAR resource reservation, and IRQ registration.
- Cross-file Compaq routines: resource discovery/configuration in `cpqphp_pci.c`, event and insertion/removal state machines in `cpqphp_ctrl.c`, NVRAM load/store in `cpqphp_nvram.c`, and debugfs in `cpqphp_sysfs.c`.
- Firmware integration through SMBIOS Type 9 slot records, PCI BIOS IRQ routing, and Compaq `$HRT` data.

## Risks

- Probe has many staged resources and only partial unwind for global one-time state; failures after one-time init leave shared mappings/event thread for later cleanup.
- The driver duplicates and mutates a `pci_bus` structure, including `bus->number`, which is fragile around modern PCI core assumptions.
- Slot registration depends on SMBIOS entries matching routing-table slot numbers; missing entries can lead to NULL `p_sm_slot` accesses in slot capability checks.
- The PCI driver has no remove callback, so hot-unbinding an individual controller is not implemented.
- Hardware register updates depend on fixed bit layouts and serialized use of `ctrl->crit_sect`.

## Test/Build Signals

- Build signal: module builds with `cpqphp.h`, `cpqphp_nvram.h`, PCI hotplug core, and x86 routing support.
- Probe signal: logs identify controller vendor/subsystem, controller capabilities, first slot mapping, and resource discovery.
- Hotplug-core signal: `/sys/bus/pci/slots/<slot>/` entries should be registered for each detected physical slot.
- Debug signal: `debugfs` directory `cpqhp` should contain one file per controller after successful probe.
- Failure signal: `msg_initialization_err`, unsupported subsystem messages, or failed `cpqhp_find_available_resources()` indicate platform/firmware mismatch.
