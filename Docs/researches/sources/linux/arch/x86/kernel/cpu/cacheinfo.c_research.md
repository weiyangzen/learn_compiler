# Research: sources/linux/arch/x86/kernel/cpu/cacheinfo.c

## Purpose
`cacheinfo.c` populates x86 cache topology and cache-control state. It converts CPUID cache descriptors into Linux `cacheinfo` leaves, derives LLC/L2 sharing identifiers, sets shared CPU maps, and manages low-level cache disable/enable sequences used when MTRR or PAT programming requires caches to be quiesced.

## Important APIs/Data Structures
- Per-CPU shared-cache masks are `cpu_llc_shared_map` and `cpu_l2c_shared_map`; global hotplug coordination uses `cpu_cacheinfo_mask`.
- CPUID parsing centers on `_cpuid4_info` and the leaf unions for CPUID leaf 4 semantics.
- Vendor-specific cache emulation includes `legacy_amd_cpuid4()` for pre-TOPOEXT AMD behavior and the Intel fallback descriptor path via `cpuid_0x2_table`.
- Main exported/externally used routines are `cacheinfo_amd_init_llc_id()`, `cacheinfo_hygon_init_llc_id()`, `init_amd_cacheinfo()`, `init_hygon_cacheinfo()`, `init_intel_cacheinfo()`, `init_cache_level()`, `populate_cache_leaves()`, `cache_disable()`, `cache_enable()`, `cache_bp_init()`, `cache_bp_restore()`, and `cache_aps_init()`.
- `memory_caching_control` records whether the kernel owns MTRR and/or PAT state and therefore needs to synchronize cache control.

## Control Flow
- Cache discovery begins with vendor-specific init. Intel prefers CPUID leaf 4 via `intel_cacheinfo_0x4()`, falling back to leaf 2 descriptors through `intel_cacheinfo_0x2()` if necessary. AMD/Hygon either use `0x8000001d` or emulate leaf-4-style data from legacy leaves.
- LLC and L2 topology are derived from APIC IDs and “threads sharing” fields. `cacheinfo_amd_init_llc_id()` and `cacheinfo_hygon_init_llc_id()` adjust for vendor/family-specific sharing rules before the generic Linux cacheinfo population runs.
- `populate_cache_leaves()` iterates all discovered leaves, fills `struct cacheinfo` entries with `ci_info_init()`, assigns stable cache IDs, and computes each leaf’s `shared_cpu_map` using `__cache_cpumap_setup()`.
- Runtime cache-control flows use `cache_disable()` and `cache_enable()`. They disable interrupts, move to CR0 no-fill mode, flush caches/TLBs, optionally disable MTRRs, and later restore CR4/PGE and MTRR state.
- Boot and hotplug use rendezvous helpers. `cache_bp_init()` initializes BSP MTRR/PAT state, while APs enter via hotplug callbacks and, when needed, a `stop_machine()` rendezvous (`cache_rendezvous_handler`) to synchronize cache control safely across online CPUs.

## Dependencies
- Depends on Linux cacheinfo core interfaces, CPU hotplug, `stop_machine`, cpumask management, and x86 CPUID/MTRR/PAT/TLB helpers.
- Pulls northbridge-specific L3 metadata through `amd_init_l3_cache()` when available.
- Consumes topology fields produced earlier in CPU identification, especially APIC IDs and package/core relationships.

## Integration Points
- `common.c` and vendor CPU init code call the vendor-specific `init_*_cacheinfo()` helpers during CPU identification.
- Linux’s generic cacheinfo sysfs machinery consumes the `num_leaves`, `info_list`, and `shared_cpu_map` data populated here.
- MTRR and PAT code paths rely on `cache_disable()` / `cache_enable()` and the boot/AP initialization helpers to avoid stale cache behavior during memory-type programming.
- CPU hotplug uses `cache_ap_register()` to install AP callbacks at `CPUHP_AP_CACHECTRL_STARTING`.

## Risks
- CPUID-based topology is vendor- and family-sensitive; the AMD fallback logic contains special cases for pre-Zen, Family 17h, and Hygon, so wrong family assumptions corrupt shared-cache topology.
- The cache disable path manipulates CR0/CR4, TLBs, and MTRRs with interrupts disabled; mistakes here can create hard-to-debug boot or resume failures.
- Hotplug rendezvous intentionally runs without the usual MTRR mutex in some cases, relying on surrounding hotplug guarantees. That assumption is fragile if call sites change.
- Cache leaf population assumes discovered leaf counts remain stable across CPUs of the same system; inconsistent CPUID virtualization could cause mismatched `info_list` layout.

## Test/Build Signals
- Build signals include optional AMD northbridge support and hotplug support being compiled in.
- Boot/runtime signals are correct `cacheinfo` sysfs output, valid LLC/L2 sharing masks, and expected `x86_cache_size` values after vendor init.
- Resume/hotplug signal quality comes from successful AP online/offline transitions without cache-control warnings or hangs.
- MTRR/PAT related regressions often show up as failures after `cache_bp_init()`, `cache_bp_restore()`, or `cache_aps_init()` on systems that rely on memory-type programming.
