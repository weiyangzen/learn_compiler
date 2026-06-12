# Research: sources/linux/drivers/crypto/bcm/util.h

## Purpose
`util.h` declares Broadcom crypto utility helpers and wraps optional debug logging macros used throughout the BCM SPU code.

## Important APIs/data structures
- Debug controls exported as globals:
  - `flow_debug_logging`
  - `packet_debug_logging`
  - `debug_logging_sleep`
- In `DEBUG` builds, macros `flow_log`, `flow_dump`, `packet_log`, `packet_dump`, and `dump_sg` emit printk/hex-dump output and optionally sleep to slow traces down.
- In non-`DEBUG` builds, those same names become empty inline stubs so call sites compile away.
- Function declarations expose the shared utility surface:
  - scatterlist helpers
  - `add_to_ctr()`
  - `do_shash()`
  - `spu_alg_name()`
  - debugfs setup/teardown
  - `format_value_ccm()`

## Control flow
This header primarily controls whether debug instrumentation is active. Every Broadcom SPU source can call `flow_log()` or `packet_dump()` unconditionally; preprocessor selection determines whether those calls expand to real logging or no-op inlines. That keeps instrumentation sites readable while avoiding runtime branches in non-debug builds.

## Dependencies
- Includes `<linux/kernel.h>` and `<linux/delay.h>` for printk, hex dump helpers, and `msleep()`.
- Includes `spu.h` for shared Broadcom crypto enums and structs used by the declared helpers.

## Integration points
- Used directly by `spu.c`, `spu2.c`, and `util.c`.
- Provides the common logging vocabulary for Broadcom request formatting, status processing, and debug header dumps.
- Exposes utility functions that higher Broadcom driver layers can call without depending on implementation internals.

## Risks
- The `DEBUG` macros can call `msleep()` during logging when `debug_logging_sleep` is set, which is useful for tracing but can materially perturb timing-sensitive paths.
- Because macro and inline names are identical across configurations, source-level behavior is consistent, but debugging side effects can disappear entirely in non-`DEBUG` builds.
- The header exports mutable global debug controls without encapsulation.

## Test/build signals
- Build behavior changes visibly with `DEBUG` because macros either expand to real code or inline stubs.
- The utility declarations here are the compile-time contract that `util.c` must satisfy.
