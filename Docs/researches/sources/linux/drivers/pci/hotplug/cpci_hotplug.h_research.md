# Research: sources/linux/drivers/pci/hotplug/cpci_hotplug.h

## Purpose
`cpci_hotplug.h` defines the shared CompactPCI hotplug interfaces, slot/controller structures, and PICMG 2.1 hot-swap CSR bit definitions used by the CompactPCI core, PCI helpers, and board-specific drivers.

## Important APIs/Data Structures
Hot-swap CSR bit constants include `HS_CSR_INS`, `HS_CSR_EXT`, `HS_CSR_PI`, `HS_CSR_LOO`, `HS_CSR_PIE`, `HS_CSR_EIM`, and `HS_CSR_DHA`. `struct slot` records CompactPCI slot number, devfn, PCI bus, current device reference, latch/adapter/extraction state, generic hotplug slot, and list node. `struct cpci_hp_controller_ops` defines callbacks for querying ENUM, enabling/disabling IRQs, and checking shared IRQ ownership. `struct cpci_hp_controller` describes the active hardware controller.

Declared APIs include controller register/unregister, bus register/unregister, start/stop, low-level CSR helpers, LED helpers, and slot configure/unconfigure helpers.

## Control Flow
The header itself provides no runtime logic beyond container conversion helpers. Board drivers provide a `cpci_hp_controller` and register one or more buses. The core then uses low-level helper prototypes to service hotplug events.

## Dependencies
The header depends on PCI core types, PCI hotplug core types, and Linux scalar/list types. It conditionally declares `cpci_hotplug_init()` as a no-op when CompactPCI support is disabled.

## Integration Points
`cpci_hotplug_core.c` uses the controller, slot, and public APIs for lifecycle and event processing. `cpci_hotplug_pci.c` implements the internal CSR and PCI scan helpers. `cpcihp_generic.c` uses the public controller/bus/start/stop APIs to provide a generic port-I/O controller.

## Risks
This header defines a `struct slot` name distinct from ACPI hotplug's `struct slot`, so implementation files must not mix headers. Controller ops are optional depending on IRQ or polling mode, so core code must validate required callbacks. Global `cpci_debug` affects diagnostics across all CompactPCI files.

## Test/Build Signals
Build signals include all CompactPCI source files compiling against these declarations and conditional no-op behavior when `CONFIG_HOTPLUG_PCI_CPCI` is disabled. Runtime signals include controller registration, bus slot registration, and CSR helper calls using the shared slot structure.
