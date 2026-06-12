# Research: sources/llvm-project/libcxx/src/include/ryu/d2fixed.h

## Purpose
This header declares the Ryu-based double-to-decimal fixed and exponential formatting entry points used by libc++ `to_chars` floating-point support.

## Important APIs and Data Structures
The declarations are `__append_n_digits`, `__append_nine_digits`, `__d2fixed_buffered_n`, and `__d2exp_buffered_n`. The formatting APIs return `to_chars_result`, write into caller-provided character buffers, and accept a `double` plus precision.

## Control Flow
This header contains declarations only. The expected control flow is implemented in the corresponding Ryu source: helper append functions write decimal digit groups into an output buffer, while fixed and exponential conversion functions format a double into the supplied `[first, last)` buffer and report success or buffer exhaustion through `to_chars_result`.

## Dependencies
The header depends on libc++ config and `<cstdint>`. It assumes `to_chars_result` is visible to includers, typically through surrounding `to_chars` implementation headers or source files.

## Integration Points
`to_chars_floating_point` code uses these declarations to call fixed and exponential double formatting backends. `ryu/common.h` supplies shared helper math and bit utilities used by the implementation side.

## Risks
Because this is a declaration header, the main risks are signature drift between declaration and implementation, namespace mismatch, missing `to_chars_result` visibility, and buffer contract violations in callers or callees.

## Test and Build Signals
Build tests should ensure declarations match the implementation object files. Formatting tests should cover fixed and exponential output for normal values, zeros, negative values, rounding at requested precision, large and small exponents, NaN/infinity handling where routed through this backend, and too-small buffers.
