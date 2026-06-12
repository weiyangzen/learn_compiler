# Research: sources/linux/drivers/char/tpm/tpm-interface.c
## Purpose
This file implements the generic TPM command execution API and common subsystem initialization. It is the main runtime layer that higher-level kernel callers and userspace char-device paths use to send TPM commands, manage PM state, query device capabilities, and expose shared helper entry points.

## Important APIs/Data Structures
- `tpm_transmit()` and `tpm_transmit_cmd()` are the main command helpers.
- `tpm_calc_ordinal_duration()` dispatches timeout estimation to TPM1 or TPM2 command tables.
- Public APIs include `tpm_is_tpm2()`, `tpm_pcr_read()`, `tpm_pcr_extend()`, `tpm_get_random()`, `tpm_auto_startup()`, `tpm_pm_suspend()`, and `tpm_pm_resume()`.
- `tpm_init()` and `tpm_exit()` register classes, allocate character-device numbers, and initialize common device I/O support.

## Control Flow
`tpm_try_transmit()` validates the outgoing header, calls the backend `.send()` op, polls or waits for completion depending on backend flags, and then calls `.recv()` unless the backend is synchronous. `tpm_transmit()` wraps that with TPM2 retry logic for `TPM2_RC_RETRY` and `TPM2_RC_TESTING`, restoring the original command header and handle area between retries. `tpm_transmit_cmd()` converts response codes into Linux or TPM error semantics and verifies a minimum response length. The public helper APIs acquire/release chip ops around TPM1 or TPM2-specific protocol helpers. PM suspend issues TPM2 shutdown or TPM1 save-state flows unless the chip is marked always powered or firmware managed.

## Dependencies
- Backend `tpm_class_ops` installed by transport drivers.
- TPM1 helpers in `tpm1-cmd.c` and TPM2 helpers in `tpm2-cmd.c`.
- Common device setup from `tpm-dev-common.c` and eventlog-related flags from `tpm.h`.

## Integration Points
- Called by `tpm-dev-common.c`, sysfs helpers, eventlog setup, hwrng reads, and any in-kernel TPM consumer that obtains a `tpm_chip`.
- Subsystem init here must succeed before `tpm_chip_register()` can expose devices.
- PM integration ties transport drivers to generic suspend/resume behavior.

## Risks
- The retry loop for TPM2 must preserve command bytes exactly; mishandling the saved header/handles would corrupt retried commands, especially with virtualized spaces.
- Polling backends rely on accurate `req_complete_mask`, `req_complete_val`, and `req_canceled` implementations from transport drivers; a bad backend can cause spurious timeout or cancel behavior here.
- PM suspend intentionally ignores some hardware errors after logging them, favoring system suspend progress over strict TPM correctness.

## Test/Build Signals
- Subsystem init signals include successful registration of `tpm` and `tpmrm` classes and char-device regions.
- Runtime diagnostics include `Operation Timed out`, `Operation Canceled`, and `tpm_recv` errors from the generic transmit path.
- TPM1 and TPM2 public helper behavior is a key integration surface for protocol tests.
