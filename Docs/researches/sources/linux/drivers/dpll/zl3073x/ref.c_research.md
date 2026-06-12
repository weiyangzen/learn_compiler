# Research: sources/linux/drivers/dpll/zl3073x/ref.c

## Purpose
This file caches and updates input-reference configuration and status for the ZL3073x driver, including frequency programming, sync control, phase compensation, measured status, and differential-pair sharing behavior.

## Important APIs/Data Structures
Exported functions are `zl3073x_ref_freq_factorize()`, `zl3073x_ref_state_update()`, `zl3073x_ref_state_fetch()`, `zl3073x_ref_state_get()`, and `zl3073x_ref_state_set()`. State is stored in `struct zl3073x_ref` from `ref.h`.

## Control Flow
`zl3073x_ref_state_fetch()` first handles the special case where an N-side differential input shares configuration with the preceding P-side input, copying cached shared state and returning early. Otherwise it refreshes monitor status, opens the reference mailbox under `multiop_lock`, reads config/frequency/sync registers plus phase compensation, and stores the results. `zl3073x_ref_state_set()` verifies invariant bytes, compares mutable config against cache, performs mailbox read-modify-write for changed fields, and updates the cached config on success. `zl3073x_ref_freq_factorize()` supports input-frequency programming by decomposing a requested frequency into one of many allowed base-frequency/multiplier pairs.

## Dependencies
The file depends on `core.h` mailbox and register helpers, `ref.h` inline decoders, and register definitions in `regs.h`.

## Integration Points
`prop.c` uses `zl3073x_ref_freq_factorize()` to validate firmware-specified input frequencies. `dpll.c` uses fetch/get/set helpers for input pin frequency changes, ref-sync control, phase adjustment, and status/FFO reporting. `core.c` uses fetch/update during startup and periodic work.

## Risks
Differential-pair sharing is the main semantic trap: the N-side fetch path intentionally skips direct hardware reads and trusts the P-side cache. Any caller assumptions about both sides being independently programmable would be wrong. Phase-comp register width also varies by chip, so using the wrong width would corrupt signed values.

## Test/Build Signals
Runtime signals include correct input pin enumeration for differential pairs, successful input-frequency changes, correct sync-control behavior, and stable status reporting. Failures usually appear as mailbox or factorization errors.
