# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-l2c.h

## Purpose
Defines the public control, measurement, and debug API for the Octeon L2 cache controller. This is the higher-level interface layered on top of the raw L2C CSR definitions.

## Important APIs/Data Structures
- Geometry and alias macros: `CVMX_L2_ASSOC`, `CVMX_L2_SET_BITS`, `CVMX_L2_SETS`, `CVMX_L2C_IDX_ADDR_SHIFT`, `CVMX_L2C_IDX_MASK`, `CVMX_L2C_TAG_ADDR_ALIAS_SHIFT`, `CVMX_L2C_ALIAS_MASK`, and `CVMX_L2C_MEMBANK_SELECT_SIZE`.
- `union cvmx_l2c_tag` is the public decoded tag format with valid, dirty, lock, use, and address fields.
- Event enums `cvmx_l2c_event` and `cvmx_l2c_tad_event` define the performance-counter vocabulary.
- Control APIs include `cvmx_l2c_config_perf`, `cvmx_l2c_read_perf`, `cvmx_l2c_get/set_core_way_partition`, `cvmx_l2c_get/set_hw_way_partition`, `cvmx_l2c_lock_line`, `cvmx_l2c_lock_mem_region`, `cvmx_l2c_unlock_line`, `cvmx_l2c_unlock_mem_region`, `cvmx_l2c_get_tag`, `cvmx_l2c_address_to_index`, `cvmx_l2c_flush`, `cvmx_l2c_get_cache_size_bytes`, `cvmx_l2c_get_num_sets`, `cvmx_l2c_get_set_bits`, `cvmx_l2c_get_num_assoc`, and `cvmx_l2c_flush_line`.

## Control Flow
The API supports several distinct flows. Performance-monitoring code selects an event for one of the counters and later reads it back. Partition-management code queries or sets which ways can be evicted by a core or by hardware clients. Lock-management code pins lines or regions, then later unlocks and flushes them. Tag-debug code translates an address to an index and reads the tag contents for a specific association. The comments repeatedly warn that some debug and flush operations must be run by only one core at a time, which is part of the effective control contract.

## Dependencies
- Includes `<uapi/asm/bitfield.h>` for the public tag union layout.
- Depends on the lower-level L2C register definitions and on model-specific cache geometry logic provided by the implementations.
- Uses physical addresses and therefore depends on callers supplying untranslated addresses where required.

## Integration Points
- Acts as the public interface for system code that tunes cache behavior, collects cache performance data, or debugs cache residency.
- Bridges generic platform code with the L2C CSR layer without forcing every caller to manipulate raw unions directly.
- The deprecated `cvmx_get_l2c_tag` wrapper exists for compatibility with older call sites.

## Risks
- Cache locking and way partitioning can damage overall performance or create starvation if used aggressively; the comments explicitly warn about leaving too few ways for normal caching.
- Flush, unlock, and debug-tag operations are serialized resources and are unsafe if multiple cores use them concurrently.
- Geometry macros delegate to runtime query functions, so incorrect model detection in those implementations would skew every address/index computation in this API.

## Test/Build Signals
- Build signals include successful use of the enums, tag union, and function declarations across cache-management code.
- Runtime validation comes from sane counter values, successful lock/unlock behavior, correct tag reads, and stable system behavior when partitions or cache flush operations are exercised.
