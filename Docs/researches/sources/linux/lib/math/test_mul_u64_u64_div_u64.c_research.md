# Research: sources/linux/lib/math/test_mul_u64_u64_div_u64.c

## Purpose
This file is a loadable test module for `mul_u64_u64_div_u64` and related generic multiply-add-divide logic. It validates exact division and roundup-style behavior across edge and random 64-bit values.

## Important APIs/Data Structures
The central data is the `test_values` array of `test_params`, containing operands `a`, `b`, divisor `d`, expected quotient, and a roundup increment. The test harness uses `test_run`, `test_init`, and includes `div64.c` under macro-renamed symbols to compile generic variants.

## Control Flow
On module load, `test_init` runs the normal exported helper, a directly included generic `mul_u64_add_u64_div_u64` variant, and on 64-bit-long builds a forced 32-bit-iteration variant. Each case compares floor division and division with `d - 1` added to emulate roundup.

## Dependencies
It depends on module/init, printk, `ktime_get_ns`, and `linux/math64.h`. The file directly includes `div64.c` after redefining symbols, so it is sensitive to internal names in that implementation.

## Integration Points
The math Makefile builds it as `test_mul_u64_u64_div_u64.o` under `CONFIG_TEST_MULDIV64`. It provides regression coverage for both native and generic division code paths.

## Risks
Including `div64.c` directly is intentionally invasive and can break if internal helper names or guard macros change. The test vectors assume wrap and saturation semantics from the helper. Runtime failures occur at module initialization.

## Test/Build Signals
Successful load logs completed test runs with test counts and elapsed nanoseconds. Any mismatch logs operands, expected result, actual result, and returns `-EINVAL` from init.
