# Research: sources/linux/include/linux/cookie.h

## Purpose
Defines a lightweight per-CPU batched cookie allocator macro for generating monotonically increasing cookie values with reduced global atomic contention.

## Important APIs/Data Structures
`COOKIE_LOCAL_BATCH` sets the per-CPU allocation batch size. `DEFINE_COOKIE(name)` declares an atomic global counter, per-CPU local storage, and a `name()` inline function that returns the next cookie, refilling the CPU-local batch from the global atomic when needed.

## Control Flow
Calls to the generated function first try to consume a per-CPU local counter. When the local batch is exhausted, the function atomically reserves a new batch from the global counter and stores it locally. The next calls on that CPU use local increments until the batch runs out.

## Dependencies
The header depends on atomics, percpu storage, and architecture local operations from `asm/local.h`.

## Integration Points
Subsystems that need cheap unique-ish sequence cookies can instantiate a generator with `DEFINE_COOKIE()`. The generated symbol is local to the translation unit unless exposed by the including code.

## Risks
Batched allocation means cookies may have gaps and are not globally contiguous by observation order. Overflow behavior follows the underlying atomic type and must be acceptable to the consumer. Per-CPU local state requires correct CPU-local access semantics.

## Test/Build Signals
Build code that instantiates `DEFINE_COOKIE()`. Runtime tests should call the generator concurrently across CPUs, verify no duplicates over practical ranges, and confirm batch refill behavior around `COOKIE_LOCAL_BATCH` boundaries.
