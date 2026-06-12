# Research: sources/linux/samples/damon/mtier.c

## Purpose

DAMON memory-tiering sample that migrates hot pages from node 1 to node 0 and cold pages from node 0 to node 1 while steering toward node-0 utilization goals.

## Important APIs and Data Structures

Uses module parameters for node address ranges, target utilization/free basis points, `detect_node_addresses`, and `enabled`; builds two `struct damon_ctx` objects with `DAMON_OPS_PADDR`, `damos` schemes, quota goals, and young-page filters.

## Control Flow

The `enabled` parameter parser starts or stops the sample. Start builds a promote context and a demote context, each with physical address regions, DAMOS migrate actions, quota policy, and filters, then calls `damon_start(ctxs, 2, true)`. Stop calls `damon_stop()` and destroys both contexts.

## Dependencies

Depends on DAMON core, physical-address DAMON operations, NUMA node online state/PFN helpers when auto-detecting ranges, DAMOS migration actions, quota goals, filters, and module parameter callbacks.

## Integration Points

Selected by `CONFIG_SAMPLE_DAMON_MTIER` and intended for systems with two NUMA memory tiers. It integrates with DAMON to enact `DAMOS_MIGRATE_HOT` and `DAMOS_MIGRATE_COLD` policies.

## Risks

Incorrect node ranges or unavailable NUMA nodes can migrate the wrong memory or fail startup; `ctxs[0]` cleanup after partial failure must be kept correct; migration policy is aggressive enough to affect workload performance.

## Test and Build Signals

Build with DAMON and DAMON_PADDR. Runtime signals include successful enable/disable via module parameter, no DAMON initialization errors, migration activity consistent with node utilization goals, and clean context destruction.
