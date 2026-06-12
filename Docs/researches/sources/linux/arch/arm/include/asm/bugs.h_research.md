# Research: sources/linux/arch/arm/include/asm/bugs.h

## Purpose
Declares architecture bug-check hooks run during ARM system initialization.

## Important APIs/data structures
- `check_writebuffer_bugs()`
- `check_other_bugs()` or a no-op macro when `CONFIG_MMU` is disabled

## Control flow
There is no executable code here; it conditionally exposes `check_other_bugs()` as either an extern or a compile-time no-op.

## Dependencies
Depends on `CONFIG_MMU` to decide whether generic “other bugs” checking exists.

## Integration points
Consumed by ARM init code that performs architecture/CPU bug detection during boot.

## Risks
The no-op fallback under !MMU means callers must not assume diagnostics always run. Actual bug coverage and severity live outside this header.

## Test/build signals
Build signal is straightforward symbol resolution or macro elision based on configuration.
