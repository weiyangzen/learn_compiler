# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-l2c.c

## Purpose
Implements executive-side control, performance counting, locking, flushing, partitioning, and debug inspection for the Octeon Level 2 cache.

## Important APIs/Data Structures
- Partitioning APIs: `cvmx_l2c_get_core_way_partition()`, `cvmx_l2c_set_core_way_partition()`, `cvmx_l2c_set_hw_way_partition()`, and `cvmx_l2c_get_hw_way_partition()`.
- Performance APIs: `cvmx_l2c_config_perf()` and `cvmx_l2c_read_perf()`.
- Locking/flush APIs: `cvmx_l2c_lock_line()`, `cvmx_l2c_lock_mem_region()`, `cvmx_l2c_unlock_line()`, `cvmx_l2c_unlock_mem_region()`, `cvmx_l2c_flush()`, and `cvmx_l2c_flush_line()`.
- Debug/tag APIs: `cvmx_l2c_get_tag()`, `cvmx_l2c_address_to_index()`, `cvmx_l2c_get_num_sets()`, and `cvmx_l2c_get_num_assoc()`.
- Internal state includes `static cvmx_spinlock_t cvmx_l2c_spinlock` and the model-specific `union __cvmx_l2c_tag`.

## Control Flow
Partitioning APIs compute valid way masks, reject illegal all-ways-blocked values on some chips, and update either legacy `L2C_SPAR*` registers or CN63XX way-partition registers. Performance setup selects events differently for CN3XXX/CN5XXX versus later TAD-based hardware. Locking a line branches sharply by model: CN63XX uses dedicated L2 cache instructions and tag verification, while older chips enter debug mode under a spinlock, arm the lock base/offset CSRs, fault the line into L2, then inspect error bits. Region lock/unlock simply align ranges and iterate line-by-line. Tag reads either use `CVMX_CACHE_LTGL2I` with `CVMX_L2C_TADX_TAG` on CN63XX or temporarily put the current core into L2 debug mode with interrupts disabled and an assembly sequence. Cache sizing helpers derive set/way counts from model and fuse state.

## Dependencies
Uses Octeon cache instruction macros, CSR definitions from `cvmx-l2c.h`, interrupt flag helpers, and spinlocks. Fuse registers and model tests are essential for correct set/way sizing.

## Integration Points
Higher-level initialization code touches L2 arbitration through other files, but this module is the main API surface for any code that needs cache partitioning, deterministic residency, or L2 debug inspection.

## Risks
Many operations are explicitly single-core critical sections and can misbehave if multiple software domains manipulate L2 simultaneously. Debug-mode tag reads disable interrupts and rely on precise assembly ordering. Model-specific differences are large, especially around CN63XX versus older parts. Incorrect alias/index handling can lock or flush the wrong lines.

## Test/Build Signals
Runtime indicators include explicit `cvmx_dprintf()` range and model errors, nonzero return values from lock attempts, and meaningful counter values from the perf APIs. There are no dedicated self-tests in the file.
