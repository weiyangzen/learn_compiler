# Research: sources/linux/drivers/char/tpm/tpm_crb_ffa.c

## Purpose
- Implements the FF-A transport side of the TPM CRB start method defined by the Arm TPM-over-FF-A ABI.
- Gives the CRB core a small exported interface for probing the FF-A partition and for signaling command or locality updates.

## Important APIs and Data Structures
- `struct tpm_crb_ffa` holds the bound `ffa_device`, negotiated ABI version, a mutex, and the cached direct-message payload structs.
- `tpm_crb_ffa_init()` exports deferred initialization for the CRB driver.
- `tpm_crb_ffa_start()` exports the CRB "start" notification entry point.
- `tpm_crb_ffa_get_interface_version()` negotiates the service ABI version.
- `tpm_crb_ffa_probe()` and `tpm_crb_ffa_remove()` bind the FF-A partition to a single global instance.

## Control Flow
- Module/linked-in initialization reaches `tpm_crb_ffa_init()`, which registers the FF-A driver when built in and reports `-ENOENT` until probe succeeds.
- `tpm_crb_ffa_probe()` verifies direct message capability, allocates the singleton state, optionally switches to 32-bit SMC mode, then queries the interface version.
- Command notifications call `tpm_crb_ffa_start()`, which serializes direct requests through `msg_data_lock` and retries `-EBUSY` responses until `busy_timeout_ms` expires.
- Error translation is centralized in `tpm_crb_ffa_to_linux_errno()`, mapping FF-A service status codes to Linux errno values.

## Dependencies
- Depends on the FF-A bus and messaging API from `<linux/arm_ffa.h>`.
- Uses kernel timing helpers (`ktime_get`, `usleep_range`) for busy retry handling.
- Includes `tpm_crb_ffa.h` for the exported interface consumed by the CRB side.

## Integration Points
- Exports `tpm_crb_ffa_init()` and `tpm_crb_ffa_start()` for the CRB TPM driver.
- Registers an `ffa_driver` matching the TPM service UUID and relies on `ffa_device` message ops for transport.
- Uses `module_param(busy_timeout_ms, ...)` to expose retry tuning.

## Risks
- The implementation is intentionally singleton-only; multiple matching partitions fail with `-EEXIST`.
- ABI compatibility checking is narrow and can reject newer minor versions depending on the returned values.
- If probe fails once, the global pointer is left as an error pointer so later callers stop retrying.
- Busy handling is polling-based and bounded only by `busy_timeout_ms`, so a misbehaving secure service can still delay commands noticeably.

## Test/Build Signals
- Build signal: file compiles only when `CONFIG_TCG_ARM_CRB_FFA` is reachable enough for the header stubs to matter.
- Runtime signal: probe logs the negotiated ABI version and warns on incompatible partitions or timed-out busy retries.
- Integration signal: success is observable indirectly when the CRB path can call `tpm_crb_ffa_start()` without `-ENOENT` or `-ENODEV`.
