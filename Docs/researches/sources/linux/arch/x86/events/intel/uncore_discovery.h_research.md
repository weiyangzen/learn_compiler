# Research: sources/linux/arch/x86/events/intel/uncore_discovery.h

## Purpose
`uncore_discovery.h` defines the wire-format constants and helper types for Intel uncore PerfMon discovery tables. It describes how discovery entries are located in MSRs or PCI DVSEC capabilities, how global and per-unit table records are decoded, and which generic discovery services are exposed to the rest of the uncore subsystem.

## Important APIs/Data Structures
- Constants such as `UNCORE_DISCOVERY_MSR`, `CBB_UNCORE_DISCOVERY_MSR`, `PACKAGE_UNCORE_DISCOVERY_MSR`, `UNCORE_DISCOVERY_TABLE_DEVICE`, and DVSEC offsets describe where discovery data is found.
- Bit-extraction macros like `UNCORE_DISCOVERY_PCI_DOMAIN()`, `UNCORE_DISCOVERY_PCI_BUS()`, `UNCORE_DISCOVERY_PCI_DEVFN()`, and `UNCORE_DISCOVERY_PCI_BOX_CTRL()` decode PCI-backed box addresses encoded in discovery records.
- `uncore_discovery_invalid_unit(unit)` provides the core validity check for both global and unit records.
- `enum uncore_access_type` distinguishes MSR, MMIO, and PCI programming models.
- `struct uncore_global_discovery` and `struct uncore_unit_discovery` model the on-table discovery records, including stride, unit count, access type, counter width, register offsets, box type, and box ID.
- `struct intel_uncore_discovery_unit` and `struct intel_uncore_discovery_type` are the in-memory rbtree nodes built by `uncore_discovery.c`.
- Function prototypes expose the discovery entrypoints, generic discovery-backed init wrappers, generic ops, helper assignment logic, and type-array assembly helpers.

## Control Flow
- The header is declarative, but it governs the discovery flow in `uncore_discovery.c`.
- `uncore_discovery()` uses the `struct uncore_global_discovery` and `struct uncore_unit_discovery` layouts defined here to parse mapped discovery tables.
- Generic initialization wrappers build `struct intel_uncore_type` objects from `struct intel_uncore_discovery_type` nodes and publish them to the generic uncore runtime.
- Generic discovered PMUs then rely on the prototypes declared here for box initialization, event enable/disable, and counter reads.

## Dependencies
- Depends on generic kernel integer types, rbtrees, perf event types, and uncore core definitions from `uncore.h`.
- Encodes hardware contracts for Intel discovery-table layout and generic PMON control bits (`GENERIC_PMON_*`).

## Integration Points
- Shared by `uncore.c` and `uncore_discovery.c`, and indirectly by platform files that opt into discovery domains.
- Defines the generic event format and raw-event masks used by dynamically discovered uncore PMUs.
- Supplies helper prototypes used when platform files combine discovery-defined types with statically declared extras.

## Risks
- The packed bitfield-style unions in the discovery structs must match the hardware table layout exactly; mistakes would corrupt all downstream type generation.
- Validity checking is intentionally simple. Future hardware extensions may need tighter validation than the current `table1/ctl/table3` nonzero and not-`-1` rules.
- The header mixes hardware wire format and higher-level in-memory discovery nodes, so ownership and semantics can be easy to blur during maintenance.

## Test/Build Signals
- Build signals: any mismatch between these definitions and `uncore_discovery.c` usage would produce compile-time field errors or runtime misparsing.
- Runtime signals: correct decoding manifests as sensible discovered type IDs, counter widths, register offsets, and PMU counts, while malformed discovery headers should trigger invalid-table logs rather than kernel faults.
