# Research: sources/llvm-project/libcxx/include/__cxx03/__random/knuth_b.h

## Purpose
Defines the standard `std::knuth_b` engine alias for the C++03 random header set.

## Important APIs/Data Structures
Exports `typedef shuffle_order_engine<minstd_rand0, 256> knuth_b;` in namespace `std`.

## Control Flow
There is no runtime control flow in this header. Including it brings in the linear congruential base engine and shuffle-order adaptor, then aliases the standard adaptor configuration.

## Dependencies
Includes `linear_congruential_engine.h` for `minstd_rand0` and `shuffle_order_engine.h` for the adaptor template.

## Integration Points
Used by `<random>` as a named predefined engine. Its sequence semantics are wholly determined by `minstd_rand0` plus a 256-entry shuffle table.

## Risks
The alias must remain exact for standard conformance. Changing either the base alias or table size would alter generated sequences and serialized state expectations.

## Test/Build Signals
Build tests should assert the alias type. Runtime tests can compare known `knuth_b` sequence values, `min`/`max`, and stream round-trip behavior inherited from `shuffle_order_engine`.
