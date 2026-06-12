# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_origin.h

## Purpose
`dfsan_origin.h` defines the `Origin` helper class for DFSan origin ids. It encodes, creates, limits, and walks origin chains that explain how taint reached memory.

## Important APIs/Data Structures
- `Origin` wraps a raw 32-bit `dfsan_origin` id.
- The upper 4 bits encode origin-chain depth; the lower bits store the chained-origin depot id.
- `isValidId()`, `raw_id()`, `isChainedOrigin()`, and `getChainedId()` inspect ids.
- `getNextChainedOrigin()` retrieves the previous origin and stack trace from `ChainedOriginDepot` and `StackDepot`.
- `CreateChainedOrigin()` inserts stack traces into `StackDepot` and `(stack_id, previous_origin)` entries into `ChainedOriginDepot`.
- `kMaxDepth` is the maximum encodable depth from the 4-bit depth field.

## Control Flow
Origin creation computes the previous depth, applies `origin_history_size`, stores the current stack trace, enforces `origin_history_per_stack_limit`, inserts or finds a chained-origin depot entry, optionally increments stack use count, and returns the encoded id. Origin reporting repeatedly calls `getNextChainedOrigin()` to walk backward through the chain.

## Dependencies
- Includes `dfsan_chained_origin_depot.h`, `dfsan_flags.h`, and `sanitizer_common/sanitizer_stackdepot.h`.
- Depends on `StackDepotPut_WithHandle()`, `StackDepotGet()`, and chained-origin depot `Put()`/`Get()`.

## Integration Points
- `dfsan.cpp` uses `Origin::CreateChainedOrigin()` when taint is created or stored and `Origin::FromRawId()` when reporting origins.
- `dfsan_flags.inc` references `Origin::kMaxDepth` as a default.
- Fork handling in `dfsan_custom.cpp` locks the depots this class uses.

## Risks
- Depth truncation is intentional but can hide older taint history when limits are reached.
- Per-stack limits prevent runaway memory growth but can suppress repeated origins.
- Depot and stack operations are not async-signal-safe, so callers must avoid creating chains in signal handlers.
- The bit layout leaves only 28 bits for chained ids; `CHECK` enforces that depot ids fit.

## Test/Build Signals
- Origin trace tests should verify creation, storage chaining, depth limiting, and per-stack limiting.
- Compile order must ensure `Origin` is visible when `dfsan_flags.inc` is expanded for defaults.
