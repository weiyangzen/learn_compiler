# Research: sources/linux/arch/xtensa/kernel/platform.c

## Purpose
- Provides default weak implementations of the platform hook API so Xtensa boots and idles even without board-specific overrides.

## Important APIs/Data Structures
- Weak definitions of `platform_init()`, `platform_setup()`, `platform_idle()`, and optional `platform_calibrate_ccount()`.

## Control Flow
- `platform_init()` and `platform_setup()` are empty fallbacks.
- `platform_idle()` executes `waiti 0`, giving a generic low-power idle behavior.
- If CPU-frequency calibration is requested but not overridden, `platform_calibrate_ccount()` logs an error and falls back to assuming 10 MHz.

## Dependencies
- Depends on printk, unit helpers, and the `ccount_freq` variable from timer support.

## Integration Points
- Used wherever the declarations from `asm/platform.h` are referenced and no stronger platform symbol is linked in.

## Risks
- The generic frequency fallback is deliberately pessimistic and only suitable as a last resort; shipping with it can distort timers badly.

## Test/Build Signals
- Build signal is successful weak-symbol linkage.
- Runtime signals are at least-functional idle behavior and a clear boot log if no timer calibration implementation exists.
