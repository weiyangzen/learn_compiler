# Research: sources/linux/drivers/watchdog/diag288_wdt.c

## Purpose
This file implements the IBM s390 diag 288 watchdog for z/VM and LPAR. It uses the firmware/hypervisor diagnostic interface to request restart behavior after watchdog expiration.

## Important APIs/data structures
The static `wdt_dev` is the watchdog device. `diag288` wraps `__diag288` and increments diagnostic statistics. `diag288_str` prepares z/VM command text by copying it, converting to EBCDIC, and uppercasing it. Watchdog ops include start, stop, ping, and set_timeout.

## Control flow
Module CPU feature matching initializes only when `S390_CPU_FEATURE_D288` is available. Init applies nowayout, allocates a command buffer on z/VM, and registers the watchdog. Start initializes diag 288 with either a z/VM command, optional conceal flag, or LPAR restart action. Ping reinitializes on z/VM and uses `WDT_FUNC_CHANGE` on LPAR. Stop cancels the diag watchdog. Exit unregisters and frees the command buffer.

## Dependencies
The driver depends on s390 machine detection, diag288/diag interfaces, EBCDIC conversion helpers, watchdog core, and CPU feature matching.

## Integration points
Module parameters `cmd`, `conceal`, and `nowayout` control z/VM command behavior and policy. The alias `vmwatchdog` supports legacy module loading.

## Risks
The `cmd` parameter is meaningful only on z/VM, while LPAR always restarts. Command conversion uses a shared module buffer, so concurrency relies on watchdog core serialization assumptions. WARN_ON is used for nonzero diag returns in VM paths before normal error handling.

## Test/build signals
Build requires s390 diag headers. Runtime validation should cover z/VM command initialization, LPAR change behavior, command buffer allocation failure, timeout updates, conceal mode, and feature-gated module loading.
