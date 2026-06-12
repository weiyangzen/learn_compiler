# Research: sources/linux/arch/x86/mm/amdtopology.c

## Purpose
Discovers AMD NUMA topology directly from northbridge PCI configuration registers during early boot and registers node memory ranges plus APIC-to-node mappings.

## Important APIs/Data Structures
- Exports `amd_numa_init()`.
- Internal helper `find_northbridge()` scans early PCI config space for supported AMD northbridge device IDs.
- Uses `nodeids[8]`, `numa_nodes_parsed`, `numa_add_memblk()`, `set_apicid_to_node()`, and early PCI access via `read_pci_config()`.

## Control Flow
- Refuses to run unless early PCI access is allowed.
- Locates a compatible northbridge, reads the node-count register, and exits early if the system is effectively UMA.
- Iterates over up to eight node-range entries, validating enabled bits, node IDs, interleaving mode, ordering, and base/limit ranges before registering them with `numa_add_memblk()`.
- If valid nodes were found, derives the core-domain size and assigns APIC IDs to parsed nodes in sequence.

## Dependencies
- Includes NUMA, memblock, PCI, ACPI, APIC, and AMD northbridge headers.
- Depends on early-boot globals such as `max_pfn` and `boot_cpu_physical_apicid`.

## Integration Points
- Built only with `CONFIG_AMD_NUMA`.
- Feeds early x86 NUMA initialization by populating node memory blocks and CPU-to-node mappings before normal allocator and scheduler setup.

## Risks
- The code assumes a limited set of AMD northbridge IDs and a fixed register layout, so unsupported hardware generations would need explicit updates.
- It rejects unsorted or interleaved node maps rather than trying to repair them, which is safer but makes topology detection brittle on odd firmware/hardware combinations.
- APIC-to-node assignment assumes a contiguous APIC layout derived from core-domain size.

## Test/Build Signals
- No file-local tests.
- Boot logs (`pr_info`/`pr_err`) are the main runtime signal, and the file is only compiled when `CONFIG_AMD_NUMA` is enabled.
