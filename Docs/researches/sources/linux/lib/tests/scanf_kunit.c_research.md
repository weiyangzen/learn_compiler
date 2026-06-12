# Research: sources/linux/lib/tests/scanf_kunit.c

## Purpose
This file tests kernel `vsscanf()` and legacy `simple_strto*()` numeric parsing across integer widths, bases, delimiters, field widths, prefixes, and deterministic pseudo-random values.

## Important APIs/Data Structures
- `test_buffer` and `fmt_buffer` hold generated input strings and scan formats.
- `check_fn` callbacks validate parsed values for each integer type.
- `numbers[]` provides boundary values copied from kstrtox-style tests.
- `rnd_state` is seeded deterministically for repeatable random-list generation.
- `number_delimiters[]` parameterizes delimiter-separated list tests.

## Control Flow
`_test()` wraps `vsscanf()`, checks the number of converted fields, and delegates value verification to a typed checker. Simple tests scan representative boundary values. List tests generate eight-value strings with different delimiters, type widths, fixed maximum field widths, and exact per-value field widths. `numbers_slice()` uses width specifiers to parse an undelimited digit stream. Prefix overflow tests document behavior when signs or `0x` prefixes meet narrow field widths. The final cases validate `simple_strtoull`, `simple_strtoll`, `simple_strtoul`, and `simple_strtol`.

## Dependencies
The file depends on KUnit, bit operations, overflow/type helpers, deterministic `prandom`, slab allocation, string formatting, and `vsscanf()`/`simple_strto*()`.

## Integration Points
The suite is named `scanf` and uses KUnit parameters for delimiter coverage. It protects kernel numeric parsing behavior used by proc/sysfs-style parsers and legacy conversion helpers.

## Risks
Some expected prefix behavior is explicitly derived from userland `sscanf`, so changes to align or diverge from libc semantics can break documented expectations. Generated random values are deterministic but still macro-heavy, which can make failures dense. Buffers are fixed at 1024 bytes and depend on generated formats staying bounded.

## Test/Build Signals
Suite init must allocate both buffers and seed `rnd_state`. Passing cases show correct conversion counts and exact parsed values for all type/format/delimiter combinations and correct end-pointer behavior for `simple_strto*()`.
