# Research: sources/linux/drivers/edac/octeon_edac-pc.c

## Purpose
- Handles EDAC reporting for Cavium Octeon primary instruction and data cache errors.
- Bridges Octeon cache-error notifiers into the EDAC device layer on a per-CPU basis.

## Important APIs/Data Structures
- `struct co_cache_error`: owns the notifier block and the allocated `edac_device_ctl_info`.
- `co_cache_error_event()`: notifier callback that reads icache/dcache error CSRs, prints diagnostics, clears sticky bits, and reports CE or UE.
- External hooks: `register_co_cache_error_notifier()`, `unregister_co_cache_error_notifier()`, and `cache_err_dcache[]`.

## Control Flow
- `co_cache_error_probe()` allocates private state, installs the notifier callback, allocates an EDAC device sized to `num_possible_cpus()`, and registers it with the EDAC core.
- After EDAC registration it subscribes to the Octeon cache-error notifier chain.
- `co_cache_error_event()` runs when the architecture layer reports a cache event:
  - It determines the current core/CPU.
  - Reads icache error CSR directly and dcache error either from `cache_err_dcache[core]` for unrecoverable events or from the live CSR otherwise.
  - Prints raw error state and `errorepc`.
  - Maps icache errors to CE, and maps dcache errors to CE or UE depending on the notifier's `event` severity.
  - Clears the sticky CSR state, with a special Octeon II dcache clear sequence.
- Remove unregisters from the notifier chain and tears down the EDAC device.

## Dependencies
- Depends on Octeon architecture helpers in `<asm/octeon/cvmx.h>` and `<asm/mipsregs.h>`.
- Requires external notifier-chain functions and the per-core `cache_err_dcache` buffer provided elsewhere in the Octeon platform code.
- Uses EDAC device-core registration only.

## Integration Points
- Exposes platform driver `"octeon_pc_edac"`.
- Integrates with architecture-level cache exception reporting rather than polling hardware locally.
- EDAC instances are laid out per CPU with two blocks (`dcache`, `icache`) under the single EDAC device.

## Risks
- The notifier returns `NOTIFY_STOP`, so it intentionally short-circuits later notifiers; that coupling matters if multiple consumers expect cache-error callbacks.
- Severity mapping for icache faults is always corrected, while dcache faults depend on the event flag; if the notifier contract changes, EDAC classification could drift.
- Real decoding is limited to raw CSR dumps and CPU identity, without address or tag-way interpretation.

## Test/Build Signals
- Successful bring-up requires both EDAC device registration and successful subscription to the Octeon notifier chain.
- No local injection facility exists; testing depends on architecture fault injection or naturally generated cache errors.
- Runtime printk output includes CSR values and `cp0_errorepc`, giving strong field-debug visibility.
