# Research: sources/linux/arch/x86/events/intel/uncore_discovery.c

## Purpose
`uncore_discovery.c` implements Intel's uncore PerfMon discovery mechanism. It parses discovery tables exposed through PCI DVSEC entries or MSRs, builds dynamic uncore type/unit trees, provides generic MSR/PCI/MMIO ops for discovered blocks, and synthesizes `struct intel_uncore_type` arrays used by the generic uncore runtime.

## Important APIs/Data Structures
- Global discovery state is held in `discovery_tables` (an rbtree of `struct intel_uncore_discovery_type`) and `num_discovered_types[]`, indexed by `enum uncore_access_type`.
- `get_device_die_id()`, `search_uncore_discovery_type()`, `add_uncore_discovery_type()`, `uncore_find_add_unit()`, and `intel_uncore_find_discovery_unit_id()` manage type and unit trees keyed by type ID, PMU index, die, and hardware box ID.
- Parsing helpers `__parse_discovery_table()`, `parse_discovery_table()`, `uncore_discovery_pci()`, and `uncore_discovery_msr()` ingest firmware-exposed tables and populate discovered units.
- `intel_generic_uncore_msr_*`, `intel_generic_uncore_pci_*`, and `intel_generic_uncore_mmio_*` implement box and event ops for discovery-defined blocks without platform-specific code.
- `intel_generic_uncore_assign_hw_event()` maps generic event/counter offsets onto discovered box control addresses, accounting for MSR, PCI, and MMIO backends.
- `intel_uncore_generic_init_uncores()` allocates `struct intel_uncore_type` objects from discovery results, and the `intel_uncore_generic_uncore_{cpu,pci,mmio}_init()` wrappers publish them to `uncore.c`.

## Control Flow
- Discovery begins when `uncore.c` calls `uncore_discovery()` with a populated `struct uncore_plat_init`. The function iterates configured discovery domains and dispatches to PCI or MSR parsing based on `base_is_pci`.
- `uncore_discovery_pci()` scans Intel PCI devices matching the configured discovery device ID, walks DVSEC capabilities for PMON entries, derives the BAR containing the discovery table, computes the die ID, and invokes `parse_discovery_table()`.
- `uncore_discovery_msr()` iterates one online CPU per logical die, reads the discovery-table base MSR, and calls `__parse_discovery_table()` for each nonzero table.
- `__parse_discovery_table()` maps the global discovery header, validates it, optionally calls a domain-specific `global_init()` hook, maps the full table, iterates unit entries, filters unsupported or ignored unit types, and inserts valid units into the discovery rbtrees with `uncore_insert_box_info()`.
- Once discovery trees exist, `intel_uncore_generic_init_uncores()` allocates one `struct intel_uncore_type` per discovered type/access method, copies the discovered register offsets, counter widths, and unit tree pointers into it, selects generic ops based on access type, and sets a shared generic `format` group.
- The generic init wrappers then publish these dynamically created types as the active `uncore_msr_uncores`, `uncore_pci_uncores`, or `uncore_mmio_uncores` arrays, allowing `uncore.c` to treat them like static platform descriptions.
- `intel_uncore_clear_discovery_tables()` walks the type/unit rbtrees and frees all dynamically allocated discovery metadata during module teardown or initialization failure.

## Dependencies
- Depends on structures and constants from `uncore.h` and `uncore_discovery.h`.
- Uses PCI config-space access, extended capability walking, `ioremap()`/`memcpy_fromio()`, MSR reads on remote CPUs, CPU topology APIs, and rbtree utilities.
- Supplies generic ops that rely on helper functions from `uncore.c`, including `uncore_msr_read_counter()`, `uncore_mmio_read_counter()`, and `uncore_mmio_exit_box()`.

## Integration Points
- Feeds discovered `struct intel_uncore_type` arrays directly into the generic uncore runtime in `uncore.c`.
- Provides generic event programming hooks for platforms whose uncore layout can be described entirely by discovery metadata.
- Supports hybrid platform configs where discovery augments platform-specific extras through `uncore_get_uncores()` and similar helpers declared in the header set.
- Uses platform-provided `units_ignore` lists and optional `global_init()` callbacks so `uncore.c` can customize discovery behavior per CPU family.

## Risks
- Discovery data is trusted enough to build PMU register mappings; malformed firmware tables or incomplete validation could produce invalid MMIO/MSR/PCI accesses.
- Die assignment is heuristic when NUMA information is missing, using detection order as a stand-in for logical die order.
- Dynamic `struct intel_uncore_type` allocation introduces ownership complexity: discovery metadata and generated types must be freed through different paths.
- `intel_generic_uncore_assign_hw_event()` assumes discovered offsets follow generic register spacing rules; hardware that deviates would need explicit platform code instead of discovery-only support.

## Test/Build Signals
- Build signals: successful compilation requires PCI DVSEC support, MSR helpers, rbtree helpers, and the uncore generic runtime symbols.
- Runtime signals: systems using discovery should expose PMUs even when no static CPU match exists; logs about invalid discovery tables, invalid box addresses, or ioremap failures indicate parse or firmware problems.
- Functional checks include correct PMU naming, box counts matching discovery data, and working event read/program paths across MSR, PCI, and MMIO discovered units.
