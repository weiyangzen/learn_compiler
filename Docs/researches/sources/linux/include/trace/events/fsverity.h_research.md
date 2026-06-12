# Research: sources/linux/include/trace/events/fsverity.h

## Purpose
`fsverity.h` defines fs-verity tracepoints for enabling Merkle trees, completing tree construction, verifying data blocks, cache hits, and verifying Merkle blocks.

## Important APIs/data structures
- `TRACE_SYSTEM` is `fsverity`.
- Trace events: `fsverity_enable`, `fsverity_tree_done`, `fsverity_verify_data_block`, `fsverity_merkle_hit`, `fsverity_verify_merkle_block`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Payloads include inode number, data/tree sizes, Merkle block index, number of levels, block position, level, and verification result.

## Control flow
fs-verity emits enable/tree-done events during setup, then per-block verification events as data or Merkle blocks are checked or found in cache.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; depends on fs-verity inode and Merkle-tree metadata supplied by filesystem implementations.

## Integration points
Used by filesystems that support fs-verity to diagnose verification cost, tree layout, and integrity failures.

## Risks
High-frequency block verification events can be noisy; block and level fields must align with fs-verity tree layout or diagnostics become ambiguous.

## Test/build signals
Build signal is tracepoint prototype compatibility; runtime signal is `events/fsverity/*` while enabling verity or reading protected files.
