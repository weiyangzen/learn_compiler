# Research: sources/linux/drivers/nvdimm/namespace_devs.c

## Purpose

This file implements namespace devices under NVDIMM regions. It creates namespace_io and namespace_pmem devices, exposes namespace sysfs attributes, manages namespace UUID/name/size/sector/holder-class changes, allocates and frees DPA resources, discovers namespaces from labels, and validates namespaces before raw/BTT/PFN/DAX driver probe.

## Important APIs/Data Structures

- Device types are `namespace_io_device_type` and `namespace_pmem_device_type`.
- Namespace sysfs attributes include `nstype`, `size`, `mode`, `uuid`, `holder`, `resource`, `alt_name`, `force_raw`, `sector_size`, `dpa_extents`, and `holder_class`.
- DPA allocation helpers include `scan_allocate()`, `shrink_dpa_allocation()`, `grow_dpa_allocation()`, `merge_dpa()`, `__reserve_free_pmem()`, and `release_free_pmem()`.
- Namespace discovery uses active `struct nd_label_ent` lists and `create_namespace_pmem()`, `scan_labels()`, and `create_namespaces()`.
- Public APIs include `nvdimm_namespace_capacity()`, `nvdimm_namespace_locked()`, `nvdimm_namespace_common_probe()`, `devm_namespace_enable()`, and `nd_region_register_namespaces()`.

## Control Flow

- Region activation calls `nd_region_register_namespaces()`, which initializes active labels, creates relevant namespace devices for the region type, assigns namespace IDs, initializes device locks, and registers devices.
- For pmem regions, `scan_labels()` validates matching label sets across all mappings, creates namespace devices from complete label sets, sorts multiple namespaces by DPA, or publishes a zero-sized seed namespace when no valid labels exist.
- Sysfs `size` changes validate UUID, alignment, DIMM availability, and capacity, then grow or shrink DPA allocations and update labels.
- Sysfs `uuid`, `alt_name`, `sector_size`, and `holder_class` changes wait for probe idle, update in-memory state, and persist label changes when applicable.
- `nvdimm_namespace_common_probe()` resolves raw or claimed namespace context, checks locked DIMMs, minimum capacity, fsdax alignment, and pmem UUID presence before a personality driver proceeds.

## Dependencies

- Uses DIMM driver data and DPA resource APIs from `dimm_devs.c`.
- Uses label access/update helpers from `label.c` and `nd.h`.
- Uses BTT/PFN/DAX type checks and seed creation helpers from their device files.
- Uses bus locking, async registration, and probe-idle synchronization from bus/core code.

## Integration Points

- `btt_devs.c`, PFN code, and `dax_devs.c` rely on holder-class and namespace claim state established here.
- `claim.c` uses namespace capacity and namespace enable wrappers.
- `dimm.c` and `label.c` populate the active-label data that namespace discovery consumes.
- Userspace namespace provisioning primarily interacts with the sysfs attributes implemented here.

## Risks

- Namespace size changes must update both DPA resources and persistent labels; partial failures can leave in-memory resources changed before label update reports an error.
- Interleaved pmem namespaces require a valid label at each mapping position with matching UUID/cookie/type; missing or duplicate labels reject discovery.
- `force_raw` can suppress BTT/PFN/DAX probing and changes the mode exposed to userspace.
- `btt_claim_class()` infers BTT v1.1 vs v2.0 from label index versions; mixed or inconsistent DIMM label states return errors.
- DPA allocation scans and merges assume ordered resource siblings and bus serialization.

## Test/Build Signals

- Runtime signals include `namespace<region>.<id>` devices, correct `mode` output, holder/holder_class transitions, and DPA extent counts.
- Provisioning tests should cover setting UUID before size, grow/shrink/delete, rename restrictions, sector size updates, and label persistence.
- Discovery tests need complete interleave label sets, missing-position labels, duplicate UUIDs, out-of-range DPA labels, and zero-label seed creation.
- Probe tests should cover locked DIMMs, too-small namespaces, active raw namespace conflicts, claim mismatch, and fsdax alignment rejection.
