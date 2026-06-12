# Research: sources/linux/arch/x86/kernel/cpu/topology_common.c

## Purpose
This file is the generic x86 CPU-topology parser and normalizer. It seeds global topology state, picks vendor-specific parsing paths, derives package/die/core identifiers from APIC IDs, and exposes helpers that higher layers use to classify CPUs as performance or efficiency cores.

## Important APIs/data structures
- `struct x86_topology_system x86_topo_system`: global topology-domain shift and width state exported to the rest of x86.
- `struct topo_scan`: transient parser state carrying the current `cpuinfo_x86`, discovered domain shifts, and AMD-specific temporary values.
- `topology_set_dom()`: updates one topology domain then propagates the same shift/count to all higher domains until a later parser overrides them.
- `get_topology_cpu_type()` and `get_topology_cpu_type_name()`: map Intel hybrid and AMD heterogenous type encodings to kernel topology type enums.
- `cpu_parse_topology()`: late parser entry point used for the active CPU after APIC access is available.

## Control flow
- `parse_topology()` initializes `cpuinfo_x86::topo` to safe defaults, handles CPUID-less or Xen PV systems with `fake_topology()`, then reads the initial APIC ID from CPUID leaf 1.
- In SMP builds it computes the `EBX.nproc` shift and dispatches by vendor: AMD/Hygon use `cpu_parse_topology_amd()`, Centaur/Zhaoxin use `parse_legacy()`, and Intel prefers `cpu_parse_topology_ext()` with legacy fallback.
- `parse_legacy()` infers core and SMT widths from CPUID leaf 4 and HT bits when no extended topology leaf is available.
- `topo_set_ids()` converts the raw APIC ID into package, die, and logical IDs and lets AMD apply family-specific fixups.
- `cpu_parse_topology()` validates discovered shifts against the global system topology, reports firmware/APIC mismatches, and finalizes per-CPU IDs.

## Dependencies
- CPUID helpers and feature tests from `asm/processor.h` and `cpu.h`.
- APIC ID access from `asm/apic.h`.
- Vendor-specific hooks such as `cpu_parse_topology_amd()`, `cpu_topology_fixup_amd()`, and `cpu_parse_topology_ext()`.
- SMP and local APIC configuration gates.

## Integration points
- Exports `x86_topo_system` and `__amd_nodes_per_pkg` for scheduler, topology, and sysfs consumers.
- Feeds logical/package/core IDs into generic CPU topology registration.
- Emits firmware-bug diagnostics when CPUID APIC IDs disagree with runtime APIC or firmware tables.

## Risks
- Legacy fallback is heuristic and can misdescribe unusual firmware or vendor encodings.
- Early parsing uses the initial APIC ID before local APIC mapping, so bad firmware data can poison topology until the late validation path notices.
- Global domain shifts must stay consistent across CPUs; asymmetric systems can trigger errors or ambiguous scheduling behavior.

## Test/build signals
- Conditional behavior depends on `CONFIG_SMP`, `CONFIG_X86_LOCAL_APIC`, and vendor CPU support options.
- Runtime evidence is mostly `FW_BUG` logging for APIC mismatches and correct exposure of package/core/thread IDs in topology consumers.
