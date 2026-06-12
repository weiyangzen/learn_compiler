# Research: sources/llvm-project/libcxx/include/__cxx03/__random/discard_block_engine.h

## Purpose
Implements `std::discard_block_engine`, an engine adaptor that emits only part of each block of generated base-engine values.

## Important APIs/Data Structures
`discard_block_engine<Engine, p, r>` exposes engine typedefs, `min`, `max`, constructors, `seed`, `operator()`, `discard`, `base`, equality operators, and stream insertion/extraction.

## Control Flow
The adaptor tracks a counter within each block of size `p`. `operator()` returns base-engine values for the first `r` positions, and when the kept portion is exhausted it advances/discards base values until the next block begins. `discard(z)` repeatedly invokes generation.

## Dependencies
Depends on engine validity from the base engine, ios forward declarations, stream helpers, and libc++ configuration.

## Integration Points
Exposed through `<random>` for standard engine adaptors such as ranlux-style engines.

## Risks
Template parameters must satisfy `0 < r <= p`; invalid values should be rejected by assertions/static checks. Counter serialization must preserve exact sequence position.

## Test/Build Signals
Build signals are instantiation with conforming base engines and parameters. Test signals include first-block outputs, boundary at `r` and `p`, seeding resets counter, discard equivalence, serialization round trip, equality, and base engine access.
