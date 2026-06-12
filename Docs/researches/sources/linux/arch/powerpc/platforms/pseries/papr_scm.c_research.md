# Research: sources/linux/arch/powerpc/platforms/pseries/papr_scm.c

## Purpose
This is the pseries Storage Class Memory driver for `ibm,pmemory` / `ibm,pmemory-v2` devices. It binds hypervisor-managed persistent-memory DRCs into guest physical space, exposes them as libnvdimm regions and DIMMs, services metadata and PDSM commands, surfaces health and performance information, and reacts to machine-check poison reports.

## Important APIs/Data Structures
- `struct papr_scm_priv`: central per-device state, holding DRC identity, mapping geometry, libnvdimm objects, health cache, flush capability, performance-stat sizing, and smart-error injection mask.
- Bind/unbind helpers: `drc_pmem_bind()`, `drc_pmem_unbind()`, and `drc_pmem_query_n_bind()` wrap `H_SCM_*` hcalls and manage the guest-physical mapping.
- Libnvdimm command handlers: `papr_scm_ndctl()`, `papr_scm_meta_get()`, `papr_scm_meta_set()`, and `papr_scm_service_pdsm()` implement metadata reads/writes and PAPR family DSMs.
- Health/perf interfaces: `drc_pmem_query_health()`, `drc_pmem_query_stats()`, `papr_pdsm_health()`, sysfs attributes under the DIMM `papr` group, and optional PMU registration.

## Control Flow
`module_init(papr_scm_init)` registers a platform driver and an MCE notifier. `papr_scm_probe()` validates required OF properties, allocates `papr_scm_priv`, queries optional metadata and health details, binds the DRC memory into the guest, creates a `resource`, optionally discovers performance-stat buffer size, and then calls `papr_scm_nvdimm_init()` to register the nvdimm bus, DIMM, and region. Runtime control then splits across several paths: libnvdimm command callbacks for metadata and PDSMs, async flush via `H_SCM_FLUSH`, sysfs reads for flags/perf/dirty shutdown, and MCE notifier handling that marks poisoned cacheline ranges as bad blocks. Removal unregisters the region/bus/PMU and unbinds the memory from the guest.

## Dependencies
This file depends heavily on libnvdimm, ndctl command structures, platform-device/OF infrastructure, pseries hypercalls in `asm/plpar_wrappers.h`, perf PMU support, and the machine-check notifier chain. It also uses NUMA helpers, resource tracking, and `nvdimm_bus_add_badrange()` poison reporting.

## Integration Points
Integration is broad: OF discovers platform devices, libnvdimm consumes the registered bus/DIMM/region, ndctl/ioctl-style DIMM commands flow through `ndctl`, sysfs exposes health/perf state, perf can register a DIMM-specific PMU, and the MCE path feeds hardware poison into region revalidation. The driver is also a direct consumer of DLPAR-created `ibm,pmemory` nodes from surrounding pseries hotplug code.

## Risks
This file carries the most subsystem coupling in the set. Bind/unbind retry loops intentionally wait until firmware finishes to avoid undefined partial mappings, so bad firmware behavior can stall probe or teardown. Metadata accesses perform manual variable-width endian conversions and are sensitive to size/offset correctness. Health caching avoids repeated hcalls but can hide short-lived changes for up to 60 seconds. The `pdsm_cmd_desc()` bounds check is suspicious (`cmd >= 0 || cmd < ARRAY_SIZE(...)`), which effectively always returns true for nonnegative enums and should be treated as a review hotspot.

## Test/Build Signals
Build signals include `module_init/module_exit`, OF match table registration, and optional `CONFIG_PERF_EVENTS` branches. Runtime diagnostics are extensive: `dev_err()` on bind, flush, health, perf, and libnvdimm failures; info logs for permission or unsupported-stat cases; and visible sysfs attributes under the DIMM `papr` directory. Validation requires booting on compatible pseries hardware or PHYP with `ibm,pmemory` devices and exercising ndctl commands, sysfs, and poison handling.
