# Research: sources/linux/arch/x86/pci/amd_bus.c

## Purpose
This file provides AMD and Hygon host-bridge discovery and legacy resource probing for x86 PCI. It extracts root-bus NUMA/link data from northbridge config registers, reconstructs host-bridge I/O and MMIO windows on older systems, enables AMD extended CF8 config-space access, and registers its initialization at postcore time.

## Important APIs/Data Structures
- `struct amd_hostbridge` and `hb_probes[]` define legacy northbridge probe targets.
- `find_pci_root_info()` locates an allocated root-info record by NUMA node and HyperTransport link.
- `alloc_pci_root_info()` and `update_res()` from `bus_numa.*` are the local resource-recording primitives used throughout.
- `early_root_info_init()` is the central legacy-probing routine.
- `amd_bus_cpu_online()` and `pci_enable_pci_io_ecs()` enable the `ENABLE_CF8_EXT_CFG` bit for extended I/O config access.
- `pci_io_ecs_init()` publishes `PCI_HAS_IO_ECS` and installs a CPU hotplug callback.
- `amd_postcore_init()` is the file's initcall entry point.

## Control Flow
`amd_postcore_init()` first filters on AMD/Hygon CPU vendors. It then calls `early_root_info_init()` to discover host bridges and `pci_io_ecs_init()` to enable extended config access.

`early_root_info_init()` exits if early PCI access is unavailable, probes known northbridge IDs, and if found uses config-map registers to allocate `pci_root_info` entries keyed by bus range, node, and link. On older CPU families it continues by reconstructing routing resources: it reads node/link defaults, tracks free I/O and MMIO apertures in `struct range` arrays, subtracts RAM and MMCONFIG windows, assigns explicit bridge windows to the matching root info, and finally attaches leftover apertures to the default node/link root. It also emits debug prints for the reconstructed topology.

`pci_io_ecs_init()` tries early PCI-based enabling of the extended CF8 bit on northbridges, then installs `amd_bus_cpu_online()` so each CPU enables the same feature on bring-up, and finally sets the `PCI_HAS_IO_ECS` probe flag.

## Dependencies
- AMD northbridge and topology definitions from `asm/amd/nb.h`.
- Raw early PCI config helpers from `asm/pci-direct.h` and `early.c`.
- NUMA/root-resource bookkeeping from local `bus_numa.h` and `bus_numa.c`.
- CPU/MSR access and hotplug infrastructure from the wider x86 kernel environment.

## Integration Points
- Populates the global `pci_root_infos` list consumed later by `x86_pci_root_bus_node()` and `x86_pci_root_bus_resources()`.
- Sets `PCI_HAS_IO_ECS`, which affects direct PCI extended configuration handling in the x86 PCI access path.
- Registers a postcore init hook so AMD-specific topology information is ready before later PCI enumeration uses it.

## Risks
- The file explicitly states that its early root probing is in maintenance mode and only supports older families; relying on it for newer hardware would be fragile.
- Resource reconstruction is heuristic and manipulates overlapping MMIO, RAM, and MMCONFIG apertures. Off-by-one errors or stale chipset assumptions can yield bad host-bridge windows.
- The code mixes early PCI, MSR access, and CPU hotplug state; failures in any one layer can silently degrade topology or extended-config support.
- NUMA fallback data derived here may disagree with ACPI `_PXM`, and the ACPI path already warns that such mismatches are possible.

## Test/Build Signals
- Build inclusion is controlled by `CONFIG_AMD_NB`.
- Clear runtime signals include `TOM`/`TOM2` logs, per-window debug prints, and presence of `PCI_HAS_IO_ECS`.
- Successful CPU hotplug registration and early northbridge detection indicate the ECS path is active.
- The global `pci_root_infos` population is the key functional output later consumed by the rest of the x86 PCI stack.
