# Research: sources/linux/drivers/crypto/ccree/cc_fips.c

## Purpose
This file integrates CryptoCell with Linux FIPS status handling and TEE/REE error synchronization. It propagates REE-side FIPS failures toward the TEE, handles TEE-originated FIPS error interrupts, and installs the notifier/tasklet machinery needed for those paths.

## Important APIs/Data Structures
- `struct cc_fips_handle`: per-device FIPS state with a tasklet, a notifier block, and a back-pointer to `struct cc_drvdata`.
- `cc_get_tee_fips_status()`: reads `GPR_HOST` and decodes TEE status bits.
- `cc_set_ree_fips_status()`: writes REE FIPS status into `HOST_GPR0` for hardware `>= CC_HW_REV_712`.
- `cc_ree_fips_failure()`: notifier callback that reports REE-side self-test failure to the TEE.
- `fips_handler()`: schedules deferred interrupt handling.
- `cc_tee_handle_fips_error()`: checks TEE status and escalates via `tee_fips_error()`.
- `fips_dsr()`: tasklet handler that processes the recorded FIPS interrupt and unmasks it afterward.
- `cc_fips_init()` / `cc_fips_fini()`: lifecycle hooks for setup and teardown.

## Control Flow
- Driver probe calls `cc_fips_init()` after debugfs setup and before SRAM/request-manager bring-up.
- For unsupported hardware revisions (`< CC_HW_REV_712`), initialization is a no-op.
- Supported hardware allocates a `cc_fips_handle`, initializes a tasklet bound to `fips_dsr()`, registers a notifier on `fips_fail_notif_chain`, and immediately checks whether the TEE had already reported an error.
- The IRQ path in `cc_driver.c` masks `CC_GPR0_IRQ_MASK` and calls `fips_handler()`, which schedules the tasklet.
- `fips_dsr()` rechecks the latched IRQ bits from `drvdata->irq`, calls `cc_tee_handle_fips_error()` if needed, and then writes back an updated interrupt mask to unmask the FIPS interrupt.
- REE-side FIPS failures arrive through the notifier callback, which calls `cc_set_ree_fips_status(false)` and logs the notification.
- Teardown unregisters the notifier and kills the tasklet.

## Dependencies
- Depends on `cc_driver.h` for MMIO access helpers, revision info, and driver-private state.
- Depends on `cc_fips.h` for exported API and bit definitions.
- Uses Linux FIPS infrastructure from `<linux/fips.h>` and notifier/tasklet APIs.

## Integration Points
- Integrated into the main driver probe/remove path through `cc_driver.c`.
- Shares interrupt state with the core ISR via `drvdata->irq`.
- Communicates with both Linux global FIPS failure infrastructure and the TEE-facing hardware status registers.

## Risks
- `fips_dsr()` computes `val = (CC_REG(HOST_IMR) & ~irq)`, which uses the register-offset macro rather than reading the current mask; that makes the unmask write path unusual and worth scrutiny.
- FIPS escalation can panic the system when `fips_enabled` is true, so false positives or stale status bits are high impact.
- The code is revision-gated; missing future hardware requirements would silently bypass FIPS synchronization.

## Test/Build Signals
- Build signal: compiled only when `CONFIG_CRYPTO_FIPS` enables the real declarations in `cc_fips.h`.
- Runtime signal: logs when notifying the TEE of REE failure and during initialization.
- Failure signal: TEE-reported errors trigger either `panic()` in FIPS mode or `dev_err()` otherwise.

