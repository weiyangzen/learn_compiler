# Research: sources/linux/drivers/ssb/scan.c

## Purpose
Enumerates cores on an SSB backplane across SSB-native, PCI, PCMCIA, and SDIO host types. It maps host address space, discovers chip identity and core count, populates `bus->devices`, and records well-known cores for later subsystem initialization.

## Important APIs/Data Structures
`ssb_core_name()` maps SSB core IDs to display names. `ssb_bus_scan()` is the main enumerator. Helpers include `scan_read32()`, `scan_switchcore()`, `ssb_ioremap()`, `ssb_iounmap()`, PCI fallback chip ID/core-count tables, and `we_support_multiple_80211_cores()`. It fills `struct ssb_bus`, `struct ssb_device`, and nested core pointers such as `bus->chipco.dev`, `bus->pcicore.dev`, `bus->extif.dev`, and `bus->mipscore.dev`.

## Control Flow
The scanner maps the requested base address, switches to core zero, reads `SSB_IDHIGH`, and determines chip identity from ChipCommon if present or fallback tables otherwise. It computes or reads the core count, validates against `SSB_MAX_NR_CORES`, remaps native SSB space for all cores, then iterates every core. Each core switch/read populates a device entry, filters unsupported duplicate 802.11 cores and dangling PCI/ethernet cores, and links special core pointers.

## Dependencies
Relies on SSB register definitions, PCI helpers when scanning PCI hosts, PCMCIA segment/core switching, SDIO enumeration reads, and MMIO mapping primitives. Compile-time feature macros gate some special-core assignments.

## Integration Points
All later SSB initialization assumes this file populated `bus->devices`, `bus->nr_devices`, chip metadata, capabilities, and special core anchors. Host-specific transport files supply the actual switch/read operations used during enumeration.

## Risks
Fallback chip ID/core-count tables are incomplete by design and default to one core on unknown chips. Filtering duplicate cores can hide hardware unless explicitly allowed. Mapping/unmapping differs by host type; errors in host-specific core switching abort scanning.

## Test/Build Signals
No local build was run for this research note. Build signals are the Kconfig/Makefile selection path for `sources/linux/drivers/ssb/scan.c`, successful compilation under the relevant config, and runtime probe logs from the bus/device registration path.
