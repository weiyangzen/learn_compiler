# Research: sources/llvm-project/libcxx/src/include/ryu/d2s_full_table.h

## Purpose

`d2s_full_table.h` stores the precomputed cached powers used by Ryu's double conversion algorithm. These tables let the implementation replace expensive arbitrary-precision scaling by fixed 64-bit split constants for powers of five and inverse powers of five.

## Important APIs and Data Structures

- `__DOUBLE_POW5_INV_SPLIT[292][2]` contains two-word cached inverse powers of five.
- `__DOUBLE_POW5_SPLIT[326][2]` contains two-word cached positive powers of five.
- Both arrays are `inline constexpr uint64_t` objects in namespace `std`, suitable for header inclusion without separate storage definitions.

## Control Flow

There is no control flow in this file. The conversion implementation indexes these arrays according to the decimal exponent being generated, then feeds the selected split constants into the 128-bit multiplication and shifting helpers from the Ryu double path.

## Dependencies

The header includes `<__config>` for namespace macros and depends on `uint64_t` being available from the including context. It is coupled to Ryu's double constants in `d2s.h` and arithmetic helpers in `d2s_intrinsics.h`.

## Integration Points

The tables are consumed by double-to-string implementation code behind `__d2s_buffered_n()` and by any Ryu fixed/scientific helpers that share double cached-power calculations. They integrate with libc++ `std::to_chars` only indirectly through `ryu.h` and `to_chars_floating_point.h`.

## Risks

A single incorrect table entry can produce rare, input-specific conversion errors that are hard to diagnose. Array lengths and bit widths must stay synchronized with Ryu's exponent ranges and `__DOUBLE_POW5_*_BITCOUNT` constants. Because these are large constexpr objects, accidental duplication or non-inline storage changes could affect binary size and ODR behavior.

## Test and Build Signals

Build signals are successful compilation of the Ryu double implementation on all supported targets. Test signals include exhaustive or randomized double round-trip tests, edge tests for minimum and maximum finite doubles, subnormals, exact powers of five and ten, and shortest-format comparisons against known-good Ryu output.
