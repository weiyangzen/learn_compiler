# Research: sources/linux/arch/x86/kernel/cpu/topology_ext.c

## Purpose
This file parses modern CPUID topology leaves for Intel and AMD and translates their subleaf encodings into the kernel's internal x86 topology-domain model.

## Important APIs/data structures
- `enum topo_types`: local view of CPUID level-type values across leaves `0x0b`, `0x1f`, and AMD `0x80000026`.
- `topo_domain_map_0b_1f` and `topo_domain_map_80000026`: lookup tables that map CPUID types to `TOPO_*_DOMAIN` indices.
- `topo_subleaf()`: decodes one CPUID topology subleaf and applies it through `topology_set_dom()`.
- `parse_topology_leaf()`: iterates subleafs until the leaf reports no more levels.
- `cpu_parse_topology_ext()`: vendor-ordered leaf selection wrapper.

## Control flow
- `cpu_parse_topology_ext()` tries Intel leaf `0x1f`, AMD leaf `0x80000026`, then legacy extended topology leaf `0x0b`.
- `parse_topology_leaf()` walks subleafs sequentially and calls `topo_subleaf()` for each valid level.
- `topo_subleaf()` validates the leaf type, warns once on unknown types, verifies consistent x2APIC ID reporting, and stores the discovered shift and logical processor count for the mapped topology domain.
- After parsing, `parse_topology_leaf()` fixes a known firmware bug where SMT level 0 reports shift 0 despite multiple siblings and then sets `X86_FEATURE_XTOPOLOGY`.

## Dependencies
- CPUID accessors from `asm/processor.h`.
- APIC and topology helpers from `cpu.h` and `asm/apic.h`.
- `get_count_order()` and kernel warning/print facilities.

## Integration points
- Called from `topology_common.c` as the preferred parser for Intel and AMD systems with extended topology leaves.
- Populates `struct topo_scan`, which downstream code uses to derive package, die, tile, module, and SMT IDs.
- Sets the `X86_FEATURE_XTOPOLOGY` capability bit to advertise successful parsing.

## Risks
- CPUID type spaces are not stable across vendors; unknown domain types are guessed by placing them above the last known domain, which is defensive but not semantically precise.
- A bad x2APIC ID in any subleaf can skew the entire topology hierarchy.
- Firmware quirks around SMT shifts require fixups and indicate the parser must tolerate partially broken hardware tables.

## Test/build signals
- Observable runtime signals are one-time warnings for unknown domain types or inconsistent APIC IDs.
- Successful builds depend only on generic x86 CPU support, but runtime coverage requires hardware exposing the relevant CPUID leaves.
