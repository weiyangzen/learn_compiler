# Research: sources/gcc/libstdc++-v3/testsuite/ext/pb_ds/example/hash_shift_mask.cc

## Purpose
In some rare cases, advance knowledge of the distribution of keys allows writing more efficient hash-related policies. In the rather simplistic case of the example, it is known in advance that all keys have 0 two lowest bits.

## Important APIs/Data Structures
- `cc_hash_table< int, char, // Hash function. simple_int_hash, equal_to<int>, // Range hashing function. shift_two_mask_range_hashing>`

## Control Flow
The file constructs one or more PBDS containers in `main()`, performs a focused operation sequence, and uses assertions or printed output to expose the intended behavior.

## Dependencies
- `functional`
- `ext/pb_ds/assoc_container.hpp`
- `ext/pb_ds/hash_policy.hpp`

## Integration Points
This file integrates with the libstdc++ PBDS extension testsuite as both executable documentation and a regression guard for the specific policy/container combination it instantiates. The concrete tags, resize policies, or node-update hooks shown here are the main integration surface with PBDS internals.

## Risks
Because these are example-style tests, they cover a narrow scenario and often assume specific ordering, hash-policy behavior, or iterator validity rules. They are strong regression guards for the demonstrated path but not exhaustive stress tests.

## Test/Build Signals
Most files are runnable examples with plain `assert` checks and sometimes `cout` output. Some also add timeout or negative-compile directives for stress or expected-failure coverage.
