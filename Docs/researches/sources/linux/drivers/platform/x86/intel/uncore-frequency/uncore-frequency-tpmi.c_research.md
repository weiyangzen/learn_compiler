# Research: sources/linux/drivers/platform/x86/intel/uncore-frequency/uncore-frequency-tpmi.c

## Purpose
This auxiliary-bus driver exposes Intel uncore frequency scaling controls through TPMI MMIO resources. It replaces the older package-scoped MSR path with per-power-domain and per-fabric-cluster controls, then registers the resulting domains with the shared uncore-frequency sysfs layer.

## Important APIs/data structures
Key structures are `tpmi_uncore_struct` for package-wide TPMI state, `tpmi_uncore_power_domain_info` for each TPMI resource, and `tpmi_uncore_cluster_info` for individual cluster sysfs entries. The shared `struct uncore_data` embedded in each cluster carries package, die, cluster, domain, agent type, and sysfs state. Read/write callbacks are `uncore_read()` and `uncore_write()`, registered through `uncore_freq_common_init()`. The driver consumes TPMI helpers: `tpmi_get_feature_status()`, `tpmi_get_resource_count()`, `tpmi_get_resource_at_index()`, `tpmi_get_platform_data()`, and `tpmi_get_linux_die_id()`.

## Control flow
`uncore_probe()` checks TPMI feature read/write block status, initializes the common uncore layer, allocates package and power-domain state, then maps each TPMI resource. For each valid UFS header it reads cluster masks and cluster offsets, creates one `uncore_data` entry per cluster, derives compute-die/domain identifiers, records agent type, and calls `uncore_freq_add_entry()`. On single-die, non-partitioned platforms it also creates a package root domain whose min/max writes fan out to all clusters. Remove tears down the root and cluster entries and exits the common layer.

## Dependencies
The file depends on the auxiliary bus, Intel TPMI core, Intel VSEC resource wrappers, MMIO accessors, `tpmi_power_domains.h`, and `uncore-frequency-common.h`. Register encodings use bitfield helpers and TPMI version macros. Runtime topology helpers are used to create Linux-facing die/domain IDs.

## Integration points
It binds to the auxiliary device name `intel_vsec.tpmi-uncore`, which is created by the TPMI enumeration driver. Its sysfs-visible behavior is delegated to the uncore-frequency common code through callbacks. It imports `INTEL_TPMI`, `INTEL_UNCORE_FREQUENCY`, and `INTEL_TPMI_POWER_DOMAIN` namespaces.

## Risks
Domain ID derivation is sensitive to `cdie_mask`, package partition, resource count, and agent-type bits; malformed firmware tables can produce skipped resources or confusing topology. Root-domain writes may update many clusters, so partial hardware failures are hard to recover. ELC fields are exposed only for supported minor versions and autonomous UFS mode, so clients must tolerate `-EOPNOTSUPP` and `-ENODATA`. Write-blocked firmware is enforced at callback time.

## Test/build signals
Build requires the TPMI, VSEC, and uncore common symbols that provide the imported namespaces. Useful runtime signals are probe logs about blocked reads, unsupported versions, invalid cluster masks, and the presence of per-domain uncore sysfs entries. Error paths remove any already-created cluster entries and call `uncore_freq_common_exit()`.
