# Research: sources/llvm-project/libcxx/include/__random/shuffle_order_engine.h

## Purpose
Implements `std::shuffle_order_engine`, an engine adaptor that keeps a table of prior engine outputs and returns values through a shuffle-index selection rule.

## Important APIs/Data Structures
The template `shuffle_order_engine<_Engine, __k>` exposes `result_type`, `table_size`, `min`, `max`, constructors from engines, seeds, and seed sequences, `seed`, `operator()`, `discard`, `base`, equality, and stream operators. State consists of base engine `__e_`, table `__v_[__k]`, and current value `__y_`.

## Control Flow
Construction and seeding call `__init`, which fills the table with `__k` engine outputs and stores one extra output in `__y_`. `operator()` computes a table index from `__y_ - min`, returns the selected table value, and replaces that slot with a new base-engine output. A floating fallback handles ratio cases that would overflow integer multiplication.

## Dependencies
Uses `equal`, seed-sequence detection, enable-if, integral constants, move support, `<cstdint>`, and iostream declarations. Internal `__ugcd` and `__uratio` support compile-time ratio reduction.

## Integration Points
Acts as a standard random engine adaptor and is used by named engines or direct users. Serialization includes the base engine, table, and current value so stream round trips preserve exact engine state.

## Risks
Index calculation must avoid overflow and produce the standard sequence for every base-engine range. The floating fallback can be sensitive to precision. Equality and streaming depend on table order matching generation order.

## Test/Build Signals
Tests should cover invalid `__k` rejection, deterministic sequences with a fixed base engine, seed overloads, move construction, `discard`, equality before and after generation, and stream round trips.
