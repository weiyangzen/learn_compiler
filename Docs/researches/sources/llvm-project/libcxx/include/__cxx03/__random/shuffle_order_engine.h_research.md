# Research: sources/llvm-project/libcxx/include/__cxx03/__random/shuffle_order_engine.h

## Purpose
Implements `std::shuffle_order_engine`, an engine adaptor that shuffles outputs from a base engine through a fixed-size table.

## Important APIs/Data Structures
Defines helper templates `__ugcd` and `__uratio`, then `shuffle_order_engine<_Engine, k>` with `table_size`, constructors, seed overloads, `operator()`, `discard`, `base`, equality, and stream operators.

## Control Flow
Initialization fills the table with `k` base-engine outputs and stores one additional output in `__y_`. Generation computes an index from `__y_ - min` scaled by `k / range`, replaces `__y_` with the table entry, refills that table slot from the base engine, and returns the new `__y_`. Compile-time ratio paths avoid overflow where possible and fall back to floating scaling otherwise.

## Dependencies
Includes `equal`, seed-sequence detection, integral/type traits, move support, `cstddef`, `cstdint`, and `iosfwd`.

## Integration Points
Used by the standard `knuth_b` alias and available as a general engine adaptor. It composes with base engine seeding and serialization.

## Risks
Index computation must stay within the table and unbiased enough for the standard algorithm. Serialization includes base engine, table, and `y`; changing order breaks persistence. Large ranges and table sizes trigger distinct integer/floating paths.

## Test/Build Signals
Known-answer tests for `knuth_b` and custom small adaptors, seed/reset behavior, stream round trips, equality including table state, and boundary table size compile assertions.
