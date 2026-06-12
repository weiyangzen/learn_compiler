# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_syncmap.c

## Purpose
Mock selftests for `i915_syncmap`, a compact mapping from context IDs to sequence numbers used for synchronization tracking.

## Important APIs/Data Structures
- `struct i915_syncmap`: tree/leaf sync map structure under test.
- Local validators: `check_syncmap_free()`, `dump_syncmap()`, `check_seqno()`, `check_one()`, `check_leaf()`.
- Subtests: init, single insert, join above/below, neighbor behavior, compaction, and random operations.

## Control Flow
The tests allocate or mutate syncmaps, insert context/seqno pairs, verify lookup results in expected leaves, and check freeing/compaction behavior. Random testing uses deterministic selftest PRNG state to stress insertion order and context distribution. The entrypoint dispatches all cases through `i915_subtests()`.

## Dependencies
Includes `../i915_selftest.h` and `i915_random.h`; depends on the syncmap implementation visible through the i915 build context.

## Integration Points
Registered as `syncmap` in `i915_mock_selftests.h`. It validates synchronization metadata used by broader request and context tracking code.

## Risks
The main risks are boundary errors at leaf joins/splits, incorrect compaction freeing live data, and nondeterministic random failures if seed handling changes.

## Test/Build Signals
Failures print syncmap dumps and return `-EINVAL` or allocation errors. Reproducibility is tied to the logged selftest seed.
