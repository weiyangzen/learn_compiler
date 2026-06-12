# Research: sources/gcc/libstdc++-v3/testsuite/ext/pb_ds/regression/hash_map_rand_debug.cc

## Purpose
This testsuite file exercises the behavior implemented in `hash_map_rand_debug.cc`.

## Important APIs/Data Structures
- `gp_hash_table<basic_type, basic_type, __gnu_pbds::test::hash, equal_type, cprobe_type1, probe_type1, resize_type1, false, allocator_type>`
- `gp_hash_table<basic_type, basic_type, __gnu_pbds::test::hash, equal_type, cprobe_type2, probe_type2, resize_type2, true, allocator_type>`
- `cc_hash_table<basic_type, basic_type, __gnu_pbds::test::hash, equal_type, cprobe_type2, resize_type3, false, allocator_type>`
- `cc_hash_table<basic_type, basic_type, __gnu_pbds::test::hash, equal_type, cprobe_type2, resize_type2, false, allocator_type>`
- `cc_hash_table<basic_type, basic_type, __gnu_pbds::test::hash, equal_type, cprobe_type1, resize_type1, true, allocator_type>`
- `rand_regression_test()`

## Control Flow
`main()` selects a PBDS test-type alias from `__gnu_pbds::test`, then forwards iteration and key-count constants into `rand_regression_test()` with a descriptive test-name string. Preprocessor constants scale the randomized workload differently for debug, simulator, and normal builds.

## Dependencies
- `regression/rand/assoc/rand_regression_test.hpp`
- `regression/common_type.hpp`
- `ext/throw_allocator.h`
- `ext/pb_ds/tag_and_trait.hpp`

## Integration Points
These files sit on the PBDS regression layer rather than the example layer. They integrate either with shared randomized harness headers under `regression/` or with DejaGNU hooks in `testsuite_hooks.h`, so failures here usually indicate a contract drift between PBDS containers and the common regression infrastructure. Local preprocessor shaping includes: #define PB_DS_REGRESSION.

## Risks
Randomized regression drivers depend on external harness helpers for operation generation and oracle checking, so the file alone does not document every exercised operation. Fixed regressions are narrower and may only guard the exact bug shape they encode.

## Test/Build Signals
Test/build signals come from `dg-do`, `dg-require-*`, timeout, and simulator-specific option directives plus the return value from `rand_regression_test()` or `VERIFY` checks in fixed regressions. DejaGNU directives present include: { dg-require-debug-mode "" }; { dg-require-time "" }; { dg-options "-DITERATIONS=5" { target simulator } }; { dg-timeout-factor 2.0 }.
