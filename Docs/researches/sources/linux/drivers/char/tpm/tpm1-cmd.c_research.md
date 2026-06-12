# Research: sources/linux/drivers/char/tpm/tpm1-cmd.c
## Purpose
This file implements TPM 1.x protocol helpers used internally by the Linux TPM subsystem. It covers timeout discovery, ordinal duration mapping, PCR read/extend, capability reads, RNG access, self-test/startup, suspend save-state, and PCR bank allocation.

## Important APIs/Data Structures
- `tpm1_calc_ordinal_duration()` maps ordinals to `chip->duration[]`.
- `tpm1_get_timeouts()` queries `TPM_CAP_PROP_TIS_TIMEOUT` and `TPM_CAP_PROP_TIS_DURATION` and applies vendor fixups.
- `tpm1_getcap()`, `tpm1_pcr_read()`, `tpm1_pcr_extend()`, and `tpm1_get_random()` are the core TPM1 command helpers.
- `tpm1_do_selftest()`, `tpm1_auto_startup()`, and `tpm1_pm_suspend()` implement lifecycle and PM flows.
- Uses packed capability structures defined in `tpm.h`, especially `cap_t`.

## Control Flow
Most helpers allocate a `tpm_buf`, marshal a TPM1 command, transmit it via `tpm_transmit_cmd()`, validate the response, and copy the resulting payload into caller-owned storage. Startup flow begins with `tpm1_get_timeouts()`, then runs `tpm1_do_selftest()`, which may issue `CONTINUE_SELFTEST` and poll PCR reads until the TPM exits self-test mode. Suspend optionally extends a dummy PCR, then repeatedly retries `SAVESTATE` when the TPM reports `TPM_WARN_RETRY`. `tpm1_get_pcr_allocation()` hardcodes the single SHA-1 bank expected for TPM1.

## Dependencies
- Generic transmit and locking helpers from `tpm-interface.c`.
- Marshaling helpers from `tpm-buf.c`.
- Timing and error-code conventions defined in `tpm.h`.

## Integration Points
- Called by `tpm-interface.c`, `tpm-sysfs.c`, `tpm-chip.c`, and suspend paths.
- Supplies TPM1-specific behavior under common entry points like `tpm_get_random()`, `tpm_pcr_read()`, `tpm_auto_startup()`, and `tpm_pm_suspend()`.

## Risks
- Timeout/duration adjustment logic contains multiple firmware workarounds; wrong heuristics can either slow the driver significantly or cause premature timeouts.
- Positive TPM return codes are sometimes converted to generic Linux errors and sometimes propagated up for higher-level interpretation, so callers must know which helpers preserve TPM semantics.
- TPM1 PCR allocation is intentionally fixed to SHA-1, which is correct for TPM1 but limits extensibility by design.

## Test/Build Signals
- Build is unconditional in `tpm.o`.
- Runtime diagnostics include adjusted timeout logs, self-test failure warnings, and suspend save-state retry timing.
- TPM1-only sysfs attributes and PCR reads are the main user-visible integration signals.
