# Research: sources/llvm-project/libcxx/include/__random/knuth_b.h

## Purpose
Defines the standard `std::knuth_b` random engine adaptor alias.

## Important APIs/Data Structures
The only API is `typedef shuffle_order_engine<minstd_rand0, 256> knuth_b;`.

## Control Flow
There is no runtime control flow in this header; behavior is provided by `shuffle_order_engine` over `minstd_rand0`.

## Dependencies
Depends on `linear_congruential_engine.h` for `minstd_rand0` and `shuffle_order_engine.h` for the adaptor template.

## Integration Points
Exposed through public `<random>` as a predefined engine adaptor.

## Risks
Changing the alias would alter standard sequence behavior. Any issues in `shuffle_order_engine` or `minstd_rand0` propagate here.

## Test/Build Signals
Compile tests should confirm alias type and deterministic sequence conformance for known seeds.
