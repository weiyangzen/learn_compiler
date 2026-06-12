# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/spl_debug.h

## Purpose

This header centralizes SSPL assertion and debugger-break macros. It maps SPL assertions to Linux `WARN_ON()` behavior and optionally invokes `kgdb_breakpoint()` when kernel debugging support is enabled.

## Important APIs/Data Structures

- `SPL_ASSERT_CRITICAL(expr)` warns when `expr` is false and, with KGDB support, enters the kernel debugger.
- `SPL_ASSERT(expr)` maps to `SPL_ASSERT_CRITICAL()` when `CONFIG_DEBUG_KERNEL_DC` is enabled, otherwise maps directly to `WARN_ON(!(expr))`.
- `SPL_BREAK_TO_DEBUGGER()` is defined as `SPL_ASSERT(0)` for unconditional debug breaks.

## Control Flow

- In KGDB-capable builds, failed critical assertions execute `WARN_ON(!(expr))` and call `kgdb_breakpoint()` if the warning condition is true.
- In non-KGDB builds, failed critical assertions warn but do not stop execution.
- In non-`CONFIG_DEBUG_KERNEL_DC` builds, normal SPL assertions warn without invoking the critical assertion wrapper.
- `SPL_BREAK_TO_DEBUGGER()` follows the same build-dependent assertion path as `SPL_ASSERT()`.

## Dependencies

- Relies on Linux `WARN_ON()` being available through include order from users of this header or related kernel headers.
- `kgdb_breakpoint()` is used when `CONFIG_HAVE_KGDB` or `CONFIG_KGDB` is defined; SSPL OS headers include `<linux/kgdb.h>`.
- This header is included by SSPL math, type, and filter files to provide shared debug behavior.

## Integration Points

- Fixed-point arithmetic uses `SPL_ASSERT()` for overflow, underflow, and domain checks.
- Filter selector code uses `SPL_BREAK_TO_DEBUGGER()` for impossible tap counts.
- Custom float packing uses `SPL_BREAK_TO_DEBUGGER()` when computed fields exceed masks.
- The macro definitions let SSPL code keep display-specific assertion names while using normal kernel warning mechanisms.

## Risks

- Assertions are warning-oriented in many builds and do not necessarily stop execution, so code must not rely on assertions for runtime input sanitization.
- `SPL_BREAK_TO_DEBUGGER()` may only warn in production-style builds, allowing a function to continue and return fallback values such as `NULL`.
- The header itself does not include `<linux/bug.h>` or `<linux/kgdb.h>`, so it relies on include context for macro/function declarations.
- Behavior changes significantly with `CONFIG_DEBUG_KERNEL_DC` and KGDB configuration, which can hide bugs in non-debug builds.

## Test/Build Signals

- Build signal: any translation unit using these macros must have `WARN_ON()` declared through its include chain.
- Debug signal: KGDB-enabled builds should break on failed `SPL_ASSERT_CRITICAL()` expressions.
- Runtime signal: invalid scaler taps or fixed-point overflow cases should produce kernel warnings even when no debugger is attached.
