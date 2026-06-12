# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.enum/check_bitmask_types.h

## Purpose
This helper header verifies enum bitmask contracts used by filesystem option enums. It centralizes type-preservation and operator-result checks so the enum tests can prove standard bitmask behavior without duplicating templates.

## Important APIs/data structures
Important APIs/data structures include local test routines `dcast`, `unpromote`, `check`; helper data structures `UT`, `check_bitmask_type`; enum constants, underlying integer casts, `static_assert` checks, and bitwise operators.

## Control flow
The test flows through compile-time `static_assert` checks and small runtime loops or helper calls that compare enumerator values and operator results. The helper header templates are instantiated by individual enum tests.

## Dependencies
direct includes `<type_traits>`, `<cassert>`, `"test_macros.h"`; libc++ test macros for dialect, exception, wide-character, and noexcept checks.

## Integration points
It integrates with the filesystem enum sub-suite and, for bitmask types, with `check_bitmask_types.h` so option enums are tested consistently across copy, directory, and permission APIs.

## Risks
enumerator numeric values are ABI- and standard-contract details, so accidental changes can break serialized assumptions or option dispatch; bitmask operators must preserve the enum type instead of promoting to integers.

## Test/build signals
25 assertion-style checks in 75 source lines.
