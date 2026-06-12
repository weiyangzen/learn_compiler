# Research: sources/linux/drivers/char/tpm/tpm_crb_ffa.h

## Purpose
- Declares the FF-A helper interface used by the TPM CRB driver.
- Provides no-op or success-returning stubs when the FF-A transport is not reachable in the build.

## Important APIs and Data Structures
- `tpm_crb_ffa_init()` initializes or probes the FF-A-backed transport.
- `tpm_crb_ffa_start(int request_type, int locality)` notifies the secure service about CRB command or locality changes.
- `CRB_FFA_START_TYPE_COMMAND` and `CRB_FFA_START_TYPE_LOCALITY_REQUEST` encode the supported request kinds.

## Control Flow
- Callers include the header and invoke `tpm_crb_ffa_init()` during CRB setup.
- If `CONFIG_TCG_ARM_CRB_FFA` is not reachable, inline stubs return `0`, letting non-FF-A builds compile without transport code.

## Dependencies
- Depends on Kconfig visibility through `IS_REACHABLE(CONFIG_TCG_ARM_CRB_FFA)`.
- Consumed by the CRB implementation rather than by user space.

## Integration Points
- Bridges the generic CRB driver and `tpm_crb_ffa.c`.
- The constants align with the FF-A service's `CRB_FFA_START` request qualifier values.

## Risks
- The stubbed `0` return values mean callers must already know whether FF-A is actually present; the header alone does not enforce runtime validation.
- The interface is intentionally minimal, so any future FF-A TPM ABI expansion requires header changes.

## Test/Build Signals
- Build signal: successful compilation in both FF-A-enabled and FF-A-disabled configurations is the main purpose of the conditional stubs.
- Review signal: this header is small enough that mismatches with `tpm_crb_ffa.c` are easy to catch during compile or link failures.
