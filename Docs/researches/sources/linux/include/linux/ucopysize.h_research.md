# Research: sources/linux/include/linux/ucopysize.h

## Purpose
This header provides object-size and overflow checks used by usercopy and related copy helpers.

## Important APIs/data structures
- `check_object_size()` validates a source or destination pointer/length pair, using hardened usercopy checks when enabled.
- `copy_overflow()` reports compile-time or runtime copy-size overflow.
- `check_copy_size()` combines compile-time object-size discovery with runtime length validation.
- Compile-time error declarations `__bad_copy_from()` and `__bad_copy_to()` flag impossible copy sizes.

## Control flow
Copy helpers call `check_copy_size()` or `check_object_size()` before copying. If the compiler knows the object is too small, build-time diagnostics can fire; otherwise runtime overflow checks and hardened usercopy validation can reject unsafe ranges.

## Dependencies
The header includes bug support and, under hardened usercopy, jump-label/static-key support. It depends on `CONFIG_HARDENED_USERCOPY`, `CONFIG_HARDENED_USERCOPY_DEFAULT_ON`, and `CONFIG_BUG`.

## Integration points
It integrates directly with `uaccess.h`, hardened usercopy, copy-to/from-user call sites, and compiler object-size analysis.

## Risks
Incorrect object-size assumptions can either miss a real overflow or reject a valid flexible object. Hardened usercopy settings change runtime behavior. Compile-time diagnostics depend on compiler visibility into object sizes.

## Test/build signals
Signals include hardened usercopy enabled/disabled builds, compile-time failures for known-bad copies, runtime rejection of oversize copies, and valid flexible-array/usercopy cases continuing to work.
