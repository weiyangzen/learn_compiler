# Research: sources/linux/drivers/cxl/core/region.c

## Purpose
`region.c` is the CXL core’s region orchestration engine. It creates and deletes `cxl_region` devices, exposes the region sysfs ABI, allocates HPA space, attaches endpoint decoders into an interleave set, commits or resets hardware decoders, translates between SPA/HPA/DPA, supports poison operations, and probes committed regions into pmem or dax bridge devices.

## Important APIs/Data Structures
- Primary state objects:
  - `struct cxl_region`
  - `struct cxl_region_params`
  - `struct cxl_region_ref`
  - `struct cxl_region_context`
  - local `struct dpa_result` and poison lookup contexts
- Key exported APIs:
  - `is_cxl_region()`
  - `cxl_validate_translation_params()`
  - `cxl_calculate_dpa_offset()`
  - `cxl_calculate_position()`
  - `cxl_calculate_hpa_offset()`
  - `cxl_add_to_region()`
  - `cxl_port_get_spa_cache_alias()`
  - `cxl_region_contains_resource()`
- User-facing sysfs controls:
  - `uuid`, `commit`, `interleave_ways`, `interleave_granularity`, `resource`, `size`, `mode`, `extended_linear_cache_size`, `locked`
  - dynamic `targetX` attributes
  - root-decoder controls `create_pmem_region`, `create_ram_region`, `delete_region`, decoder `region`
- Important internal helpers:
  - region construction/commit: `alloc_hpa()`, `cxl_region_setup_targets()`, `cxl_region_decode_commit()`, `cxl_region_decode_reset()`
  - attach logic: `cxl_region_attach()`, `cxl_region_attach_auto()`, `cxl_port_attach_region()`
  - translation logic: `cxl_dpa_to_hpa()`, `region_offset_to_dpa_result()`, `unaligned_dpa_to_hpa()`
  - probe logic: `cxl_region_probe()`

## Control Flow
- Region creation begins either explicitly from root-decoder sysfs (`create_*_region_store()`) or implicitly from endpoint autodiscovery through `cxl_add_to_region()`.
- Configuration order is enforced by state checks in sysfs stores: interleave ways and granularity must be set before `size`, PMEM requires a UUID before HPA allocation, and most changes stop once the region reaches active/commit states.
- HPA allocation uses `alloc_free_mem_region()` under the root decoder resource, aligned to 256 MB times interleave ways, and records the result in `params.res`.
- Attach flow:
  - `cxl_region_attach()` validates endpoint capabilities and mode.
  - Intermediate ports get a `cxl_region_ref` via `cxl_port_attach_region()`.
  - `cxl_region_setup_targets()` walks each endpoint’s path from root to endpoint, programming or validating target lists and interleave properties per switch/host bridge.
- Commit flow:
  - `commit_store()` calls `__commit()`.
  - `__commit()` invalidates CPU caches for the HPA range, then `cxl_region_decode_commit()` commits each decoder bottom-up from endpoint toward root.
  - Reset/uncommit uses `queue_reset()`, `device_release_driver()`, and `cxl_region_decode_reset()` to tear down programmed decoders.
- Autodiscovery flow:
  - `cxl_add_to_region()` derives the root decoder and translated HPA window from an endpoint decoder.
  - It finds or constructs a matching empty region, attaches the endpoint, and auto-probes the region if the region is already committed.
- Translation and poison flow:
  - `cxl_dpa_to_hpa()` and inverse helpers implement CXL interleave math, including special handling for mod-3 / x3/x6/x12 unaligned regions and optional root-specific SPA/HPA translation callbacks.
  - Debugfs poison injection/clear first validates a region offset, resolves it back to `(memdev, dpa)`, then issues poison mailbox commands.
- Probe flow:
  - `cxl_region_probe()` verifies committed state, registers notifiers, enables poison debugfs if possible, registers EDAC, and finally creates either a pmem bridge device or dax region bridge depending on `cxlr->mode`.

## Dependencies
- Heavy use of `cxl_rwsem.region` and `cxl_rwsem.dpa` for state and translation safety.
- Device-model integration with the `cxl` bus, plus PMEM and DAX bridge helpers from `region_pmem.c` and `region_dax.c`.
- Root decoder objects and topology helpers from `port.c`.
- Kernel resource tree, memory hotplug / node notifications, debugfs, sort, UUID helpers, memory tiers, and optional poison / EDAC support.

## Integration Points
- Serves as the glue between low-level CXL decoder topology and higher-level pmem/dax exposure.
- Exports translation helpers for external modules under the `cxl_translate` namespace.
- Participates in user ABI via region sysfs and decoder sysfs links.
- Hooks into debugfs for poison operations and into node/memory-tier notifiers for performance attributes.
- Uses root-decoder optional callbacks for platforms where SPA-to-HPA translation is not identity.

## Risks
- This is the most stateful file in the subset: misordered transitions can strand resources, decoders, or sysfs-visible partial configurations.
- Interleave math is complex, especially for x3/x6/x12 and unaligned MOD3 cases; translation bugs would corrupt poison targeting and address reporting.
- Region attach / detach spans multiple ports and decoders; partial failure must unwind region refs, target maps, and decoder ownership correctly.
- Cache invalidation before commit/reset is architecture-dependent; unsupported platforms can block teardown/commit.
- Probe intentionally no-ops if RAM-backed regions overlap online System RAM, which can leave “committed but unmanaged” regions.

## Test/Build Signals
- Large user-facing ABI surface through many sysfs attributes and debugfs poison files.
- Extensive `dev_dbg`, `dev_warn`, `dev_err`, assertions, and namespace exports provide good observability in debug kernels.
- Contains the local `cxl_region_driver`, so successful `cxl_region_init()` is a build/runtime requirement for region functionality.
- No selftests in this file; realistic validation requires topology construction, commit/uncommit, and translation / poison exercises.
