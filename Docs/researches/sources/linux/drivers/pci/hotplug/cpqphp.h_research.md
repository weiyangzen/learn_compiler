# Research: sources/linux/drivers/pci/hotplug/cpqphp.h

## Purpose

This header is the central private contract for the Compaq PCI hotplug driver. It defines BIOS table layouts, controller MMIO register layout, slot and function bookkeeping, resource list structures, event codes, error/status constants, shared globals, cross-file function prototypes, and inline hardware helpers.

## Important APIs/Data Structures

- SMBIOS structures `smbios_entry_point`, `smbios_generic`, and `smbios_system_slot` describe firmware slot metadata used during controller slot registration.
- Hardware structures `ctrl_reg`, `hrt`, and `slot_rt` document MMIO and Hotplug Resource Table layouts; companion enums provide `offsetof()`-derived register offsets.
- Runtime objects are `struct controller`, `struct slot`, `struct pci_func`, `struct pci_resource`, `struct event_info`, `struct irq_mapping`, and `struct resource_lists`.
- Shared globals include `cpqhp_ctrl_list`, `cpqhp_slot_list[256]`, `cpqhp_routing_table`, `cpqhp_debug`, `cpqhp_legacy_mode`, `cpqhp_nic_irq`, and `cpqhp_disk_irq`.
- Inline helpers operate controller registers for SOGO, LEDs, slot enable, slot power, latch/presence reads, speed detection, wait queues, and resource-list return.

## Control Flow

The header does not own module flow, but it shapes flow across the driver. `cpqphp_core.c` creates controllers and slots using these structures, `cpqphp_ctrl.c` consumes event constants and inline register helpers for insert/remove state machines, `cpqphp_pci.c` populates and consumes `pci_func` and `pci_resource` lists, `cpqphp_nvram.c` persists controller resource lists, and `cpqphp_sysfs.c` displays them through debugfs.

The inline register helpers form the low-level hardware-control flow: callers update LED, slot power, or enable bits, call `set_SOGO()`, then call `wait_for_ctrl_irq()` to wait for the controller state machine to finish.

## Dependencies

- Linux interrupt, I/O, delay, mutex, and signal scheduling APIs.
- x86 PCI BIOS routing structures from `<asm/pci_x86.h>` for `cpqhp_routing_table_length()`.
- Kernel PCI speed enums, hotplug slot structures, timer lists, wait queues, work structs, debugfs dentries, and PCI device/bus types through included or including headers.

## Integration Points

- The Linux PCI hotplug core consumes `struct hotplug_slot` instances embedded in `struct slot`.
- PCI core integration is represented by `struct pci_dev`, `struct pci_bus`, config-space helpers, and resource programming routines declared here.
- Firmware integration uses SMBIOS, the `$HRT` Hotplug Resource Table, and optional Compaq NVRAM persistence.
- Hardware integration is via `ctrl->hpc_reg` MMIO offsets and bit-level LED, power, interrupt, and slot-status operations.

## Risks

- The header centralizes many mutable global lists without a single explicit locking model; callers must coordinate with controller mutexes and PCI rescan locks themselves.
- Several structures mirror packed firmware or MMIO layouts, so compiler packing and offset assumptions are critical.
- Inline helpers perform direct read-modify-write cycles on shared controller registers; missing `ctrl->crit_sect` locking in callers can race hardware state.
- `wait_for_ctrl_irq()` sleeps for a fixed interval and only reports signals, so hardware timeouts are weakly distinguished from normal completion.
- `cpqhp_routing_table_length()` uses `BUG_ON()` if the routing table has not been initialized.

## Test/Build Signals

- Build signal: all Compaq hotplug translation units must compile against the same structure and prototype definitions.
- Runtime signal: debug logging and debugfs output should show consistent controller, slot, and resource-list state using the shared structures.
- Hardware signal: LED, power, latch, presence, and speed helpers should produce values matching physical slot state.
- Failure signal: inconsistent `cpqhp_slot_list` entries, incorrect slot numbers, or corrupted resource lists usually point to misuse of the contracts defined here.
