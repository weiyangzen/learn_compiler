# Research: sources/llvm-project/libcxx/modules/std/random.inc

## Purpose
This module fragment contributes random-number engine, adaptor, distribution, and entropy source exports to the named `std` module. It does not implement the facility; it re-exports names already declared by the corresponding libc++ headers so importers see the expected standard surface.

## Important APIs/Data Structures
The exported API surface in this fragment includes: `uniform_random_bit_generator`, `linear_congruential_engine`, `mersenne_twister_engine`, `subtract_with_carry_engine`, `discard_block_engine`, `independent_bits_engine`, `shuffle_order_engine`, `knuth_b`, `minstd_rand`, `minstd_rand0`, `mt19937`, `mt19937_64`, `ranlux24`, `ranlux24_base`, `ranlux48`, `ranlux48_base`, `default_random_engine`, `random_device`, `seed_seq`, `generate_canonical`, `uniform_int_distribution`, `uniform_real_distribution`, `bernoulli_distribution`, `binomial_distribution`, and 16 more names.

## Control Flow
During module generation, the fragment is textually included inside the `std` module declaration; preprocessor feature gates decide which `using` declarations become part of the exported namespace. There is no runtime control flow.

## Dependencies
The fragment depends on the matching libc++ header declarations being available before these `using` declarations are processed. Conditional exports are controlled by `_LIBCPP_HAS_RANDOM_DEVICE`.

## Integration Points
It integrates with libc++'s named-module assembly for `std`; consumers that write `import std;` rely on this fragment to expose the same names that traditional includes expose for this header family.

## Risks
The main risk is export/header drift: a name can be implemented in headers but omitted from the module, exported under the wrong standard-version gate, or exposed when the underlying configuration disables the facility. Disabled placeholder blocks also need tracking so future implementation work does not silently remain unexported.

## Test/Build Signals
Useful signals are libc++ module builds, `import std;` smoke tests for this header family, feature-macro configuration builds, and conformance tests that use these names through module import rather than textual inclusion.
