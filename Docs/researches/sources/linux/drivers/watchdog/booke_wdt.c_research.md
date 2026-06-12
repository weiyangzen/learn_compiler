# Research: sources/linux/drivers/watchdog/booke_wdt.c

## Purpose
This file implements the PowerPC Book-E watchdog using CPU time control/status special-purpose registers. It exposes a single watchdog-core device for per-CPU hardware watchdog configuration.

## Important APIs/data structures
The static `booke_wdt_dev` is the registered `struct watchdog_device`. `booke_wdt_ops` provides start, stop, ping, and set_timeout. `period_to_sec` and `sec_to_period` convert between user-visible seconds and Book-E watchdog period encodings, with a special E500 implementation based on `ppc_tb_freq`.

## Control flow
Module init sets firmware version from `cur_cpu_spec`, converts the module period parameter into a timeout, applies nowayout, sets max timeout, optionally starts the watchdog, and registers with watchdog core. Start, stop, ping, and period updates execute on every CPU through `on_each_cpu`, manipulating `SPRN_TCR` and `SPRN_TSR`. Exit unregisters the device.

## Dependencies
The driver is architecture-specific to PowerPC Book-E and uses `asm/reg_booke.h`, `asm/time.h`, SMP helpers, and watchdog core. E500 builds also use 64-bit division helpers.

## Integration points
Module parameters `booke_wdt_enabled`, `booke_wdt_period`, and `nowayout` control boot activation and policy. The watchdog is not platform-discovered; it is registered by module init when built for the relevant architecture.

## Risks
Watchdog state is per CPU, so failures in cross-CPU calls can leave inconsistent hardware state. On E500, timeout conversion depends on timebase frequency and period bounds. Stop can only effectively disable by clearing interrupt enable and using the maximum period behavior documented in the comments.

## Test/build signals
Build coverage requires PowerPC Book-E configuration, with and without `CONFIG_PPC_E500`. Runtime validation should check module parameter behavior, all-CPU pinging, timeout updates, and correct watchdog registration/unregistration.
