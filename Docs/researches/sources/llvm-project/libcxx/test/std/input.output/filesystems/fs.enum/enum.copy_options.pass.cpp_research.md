# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.enum/enum.copy_options.pass.cpp

## Purpose
This test validates the standard constants and type properties of `std::filesystem::copy_options`. It confirms enumerator values, strong enum typing, and bitmask support where the standard marks the enum as a bitmask type.

Standard synopsis cues from the file: `<filesystem>` `enum class copy_options;`.

## Important APIs/data structures
Important APIs/data structures include local test routines `ME`, `test_bitmask_binary_operations`, `main`; type aliases or typedefs including `E = fs::copy_options`, `fs::copy_options E`, `std::underlying_type<E>::type UT`, `check_bitmask_type<E, E::skip_existing, E::update_existing> BitmaskTester`; enum constants, underlying integer casts, `static_assert` checks, and bitwise operators.

## Control flow
The test flows through compile-time `static_assert` checks and small runtime loops or helper calls that compare enumerator values and operator results. The helper header templates are instantiated by individual enum tests.

## Dependencies
direct includes `<filesystem>`, `<type_traits>`, `<cassert>`, `"check_bitmask_types.h"`, `"test_macros.h"`; libc++ test macros for dialect, exception, wide-character, and noexcept checks.

## Integration points
It integrates with the filesystem enum sub-suite and, for bitmask types, with `check_bitmask_types.h` so option enums are tested consistently across copy, directory, and permission APIs.

## Risks
enumerator numeric values are ABI- and standard-contract details, so accidental changes can break serialized assumptions or option dispatch; bitmask operators must preserve the enum type instead of promoting to integers.

## Test/build signals
lit directives: UNSUPPORTED: c++03, c++11, c++14; 22 assertion-style checks in 133 source lines.
