# Research: sources/linux/arch/x86/kernel/cpu/topology_amd.c

## Purpose
This file implements AMD/Hygon-specific CPU topology parsing and post-processing, including legacy leaf handling, TOPOEXT fixups, node-ID capture, and LLC/core-ID adjustments.

## Important APIs/data structures
- Main parser entry points:
  - `cpu_parse_topology_amd()`
  - `cpu_topology_fixup_amd()`
- Parsing helpers:
  - `parse_8000_0008()`
  - `parse_8000_001e()`
  - `parse_fam10h_node_id()`
  - `topoext_fixup()`
  - `legacy_set_llc()`
- Uses `struct topo_scan` to accumulate domain shifts and AMD node metadata.

## Control flow
The AMD parser first optionally captures CPU type from leaf `0x80000026`, then prefers modern extended-topology parsing (`0x26`/`0xb`), falls back to leaf `0x80000008` for package/core sizing, and finally uses leaf `0x8000001e` or the family 10h node-ID MSR to fill in APIC ID, SMT shift, node count, and LLC identity. `topoext_fixup()` can re-enable disabled AMD TOPOEXT via an MSR on certain families/models before parsing. After parsing, `legacy_set_llc()` ensures an LLC ID exists and `cpu_topology_fixup_amd()` adjusts `core_id` relative to multi-node packages on older families.

## Dependencies
- CPUID/MSR accessors, AMD/Hygon vendor IDs, and cacheinfo helpers.
- Global feature bits such as `X86_FEATURE_TOPOEXT`, `X86_FEATURE_XTOPOLOGY`, and `X86_FEATURE_AMD_DCM`.

## Integration points
- Invoked by generic x86 topology parsing for AMD/Hygon CPUs.
- Supplies node/core/LLC information later used by cacheinfo, scheduler topology, and reporting code.

## Risks
- The code carries several legacy/family-specific heuristics because some topology data is not fully enumerated in hardware.
- Re-enabling TOPOEXT through an MSR is a firmware workaround and therefore inherently model-sensitive.
- Hygon special casing around package shifts indicates nonuniform semantics that are easy to regress.

## Test/build signals
- Runtime topology correctness is the main signal: package/node/core IDs and LLC mapping must look sensible on AMD/Hygon systems.
- Build-time coverage is straightforward but does not validate the family/model heuristics.
