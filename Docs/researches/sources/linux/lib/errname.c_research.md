# Research: sources/linux/lib/errname.c

## Purpose

`errname.c` maps Linux errno values to symbolic names such as `EIO` or `-EIO` for diagnostics and tracing.

## Important APIs and Data Structures

- `names_0[]` stores common errno names indexed directly by positive errno value.
- `names_512[]` stores internal kernel errno names in the 512 range.
- `__errname()` returns the stored negative-form string for an unsigned errno.
- `errname()` is the exported API that preserves the sign convention of the input.

## Control Flow

Compile-time `E()` macros place known errno names into sparse arrays and use `BUILD_BUG_ON_ZERO()` to reject unexpected ranges. `__errname()` first checks the low errno table, then the internal 512-range table, then a MIPS-specific `EDQUOT` special case. `errname()` calls `__errname(abs(err))`; if the original input was positive it skips the leading `-`, while negative inputs keep it.

## Dependencies

The file depends on architecture errno definitions, `static_assert()` for alias assumptions, array helpers, `abs()`, `IS_ENABLED(CONFIG_MIPS)`, and the exported `linux/errname.h` API.

## Integration Points

Kernel code that wants a compact symbolic errno can call `errname()` and fall back to numeric printing when it returns `NULL`. The table covers both user-visible errno constants and selected internal kernel restart/probe errors.

## Risks

The table intentionally omits unknown or out-of-range errno values. Architecture-specific errno layouts are handled by conditionals and assertions, but new errno constants may require table updates. Positive and negative inputs return different string forms by design.

## Test and Build Signals

Build signals include successful static assertions for aliases like `EAGAIN == EWOULDBLOCK`. Runtime checks should cover positive, negative, zero, unknown, low-range, 512-range, and MIPS `EDQUOT` inputs.
