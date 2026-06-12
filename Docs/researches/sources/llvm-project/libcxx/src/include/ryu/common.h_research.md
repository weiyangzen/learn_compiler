# Research: sources/llvm-project/libcxx/src/include/ryu/common.h

## Purpose
This header provides small common helpers from the Ryu floating-point formatting implementation used by libc++ conversion code. It focuses on decimal length, logarithm approximations, power-of-five bit estimates, and bit extraction for floats and doubles.

## Important APIs and Data Structures
The APIs are `__decimalLength9(uint32_t)`, `__pow5bits(int32_t)`, `__log10Pow2(int32_t)`, `__log10Pow5(int32_t)`, `__float_to_bits(float)`, and `__double_to_bits(double)`. The functions are inline and hidden from ABI.

## Control Flow
`__decimalLength9` uses threshold comparisons to return the number of decimal digits for values below one billion. The log and power helpers use fixed-point multiply-and-shift approximations with asserted valid input ranges. Bit extraction copies floating-point object bytes into unsigned integers with `memcpy` to avoid aliasing violations.

## Dependencies
The header depends on libc++ assertion/config headers plus `<cstdint>` and `<cstring>`. It is wrapped in `std` namespace and preserves original Ryu formatting choices by disabling clang-format for the body.

## Integration Points
Ryu source files such as `f2s`, `d2s`, and fixed-format conversion code include these helpers for fast formatting calculations. `d2fixed.h` declares APIs that conceptually share the same Ryu formatting subsystem.

## Risks
The approximation helpers have strict input range assumptions enforced by internal assertions; using them outside those ranges can produce wrong results in unchecked builds. `__decimalLength9` assumes the argument is not ten digits. Endianness is not an issue for raw bit extraction into integer values via `memcpy`, but callers interpret the result as IEEE bit layout.

## Test and Build Signals
Tests should cover digit lengths from 1 through 9 digits, boundary values for each threshold, valid exponent ranges for log helpers, and known bit patterns for representative floats and doubles including zero, negative zero, infinities, and NaNs.
