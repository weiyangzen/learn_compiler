# Research: sources/linux/arch/x86/pci/common.c

## Purpose
This file is the central x86 PCI policy and glue layer. It owns probe flags, exposes raw PCI read/write wrappers, supplies root-bus `pci_ops`, applies DMI and command-line policy, drives root-bus scanning, fixes up device resources, installs MSI-domain defaults, and exposes several architecture-specific `pcibios_*` hooks used by the generic PCI core.

## Important APIs/Data Structures
- Global state such as `pci_probe`, `raw_pci_ops`, `raw_pci_ext_ops`, `pci_routeirq`, `pcibios_last_bus`, and `pci_config_lock` defines the x86 PCI operating mode.
- `raw_pci_read()` and `raw_pci_write()` multiplex between base and extended config-space access providers.
- `pci_root_ops` is the `struct pci_ops` used for x86 root buses.
- DMI callbacks `can_skip_ioresource_align()`, `set_bf_sort()`, `assign_all_busses()`, and `set_scan_all()` encode platform policy adjustments.
- `pcibios_scan_root()` performs per-root-bus enumeration using x86 NUMA/resource helpers.
- `pcibios_setup()` parses `pci=` command-line options and mutates `pci_probe` and related globals.
- `pcibios_device_add()`, `pcibios_enable_device()`, and `pcibios_disable_device()` are lifecycle hooks for discovered devices.

## Control Flow
Early boot code and DMI checks set flags in `pci_probe` and related globals. `pcibios_setup()` may further override behavior through command-line options such as `conf1`, `nocrs`, `assign-busses`, `use_e820`, `routeirq`, or `skip_isa_align`.

When a root bus is scanned, `pcibios_scan_root()` allocates `pci_sysdata`, resolves the bus NUMA node through `x86_pci_root_bus_node()`, populates resources through `x86_pci_root_bus_resources()`, and calls `pci_scan_root_bus()`, followed by `pci_bus_add_devices()`. During device discovery, `pcibios_fixup_bus()` reads bridge bases and calls `pcibios_fixup_device_resources()` to clear BIOS-unassigned BARs or ROMs when policy flags request it. Later, `pcibios_device_add()` associates firmware ROM blobs and an MSI domain, and `pcibios_enable_device()` turns on resources and legacy IRQ routing if MSI is not in use.

`pcibios_init()` is the global finalization step: it verifies some raw PCI access path exists, sets cache-line size, surveys resources, and optionally sorts buses breadth-first.

## Dependencies
- Generic PCI and PCI-ACPI infrastructure from Linux core headers.
- x86 platform hooks and globals from `asm/pci_x86.h`, `asm/io.h`, `asm/acpi.h`, `asm/irqdomain.h`, and related headers.
- Root-resource and NUMA helpers implemented in local files, especially `bus_numa.c`.
- Optional ACPI add/remove callbacks and MSI domain handling from the wider kernel PCI stack.

## Integration Points
- Consumes `raw_pci_ops` providers from low-level access files such as `direct.c` or CE4100-specific code.
- Calls into ACPI add/remove bus hooks and uses ACPI IRQ infrastructure when installed.
- Uses local root-resource data from AMD/Broadcom/native discovery via `x86_pci_root_bus_node()` and `x86_pci_root_bus_resources()`.
- Exposes the canonical x86 `pcibios_*` hooks consumed by the generic PCI core.

## Risks
- `pci_probe` is a dense flag word with many cross-cutting behaviors; conflicting command-line, DMI, and platform defaults can be difficult to reason about.
- Resource fixup policy can intentionally zero BARs or ROMs, so mistakes here can hide devices or prevent later assignment.
- The file sits at the boundary between firmware, architecture, and generic PCI logic; a bad assumption in one layer propagates widely.
- Root-bus setup relies on correct cooperation from local resource providers; if they fall back to defaults unexpectedly, the system may still enumerate but with weaker aperture constraints.

## Test/Build Signals
- Build inclusion is unconditional in the x86 PCI Makefile.
- Runtime logs around bfsort, scan-all, assign-busses, cache-line size, and missing raw PCI support are key observability signals.
- Correct operation is reflected by successful root-bus scanning, populated MSI domains, and working `raw_pci_read()/write()` dispatch.
- `pci_ext_cfg_avail()` provides a compact runtime signal of whether an extended config-space provider is active.
