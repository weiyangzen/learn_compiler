# Research: sources/linux/arch/arm64/kernel/cpu_errata.c

## Purpose
- Collects ARM64 CPU erratum detection logic and publishes the architecture's capability table describing which mitigations or workarounds apply to which CPU revisions.

## Important APIs/data structures
- `cpu_errata_set_target_impl()` lets code override local MIDR probing with an explicit list of implementation IDs.
- `is_midr_in_range_list()` and helper matchers such as `is_affected_midr_range()`, `is_affected_midr_range_list()`, `is_kryo_midr()`, and special-case predicates evaluate erratum applicability.
- Helper callbacks like `cpu_enable_trap_ctr_access()`, `cpu_enable_cache_maint_trap()`, `cpu_enable_impdef_pmuv3_traps()`, and `cpu_enable_sme_dvmsync()` apply mitigation state on affected CPUs.
- `arm64_errata[]` is the exported capability table tying descriptive strings, capability bits, match logic, and optional enable callbacks together.

## Control flow
- The matching path first chooses either live MIDR or a supplied implementation list, then compares current or target CPUs against `midr_range` or list-based descriptors, while optionally excluding fixed revisions through `fixed_revs`.
- Each capability-table entry describes an erratum or mitigation: when cpufeature code evaluates the table, matching predicates decide applicability and optional `cpu_enable` hooks program sysregs or mitigation state per CPU.
- The file also includes a few boot-time configuration hooks such as the static-key enablement for erratum 4311569.

## Dependencies
- Depends on cpufeature infrastructure, MIDR decoding helpers, system-register access, KVM hyp context helpers, per-CPU topology information, and mitigation helpers for Spectre and related issues.

## Integration points
- This file is consumed by the ARM64 cpufeature bring-up code and indirectly influences alternative patching, trap behavior, speculation mitigations, PMU handling, and virtualization quirks.

## Risks
- The capability table is effectively a policy database for real hardware revisions, so incorrect revision bounds can over-mitigate, under-mitigate, or block CPU bring-up.
- Many entries are config-gated and some are weak local CPU features, so ordering and semantics matter when mixed systems or late CPU onlining are involved.
- Some mitigations rely on firmware cooperation or on executing in EL2; the comments call this out for specific errata, and mismatched assumptions can produce a false sense of safety.

## Test/build signals
- Build behavior varies heavily with erratum-related `CONFIG_ARM64_ERRATUM_*`, Spectre, KVM, and PMU configs.
- Runtime signals come from boot logs, cpufeature state, and mitigation reporting rather than a standalone test in this file.
