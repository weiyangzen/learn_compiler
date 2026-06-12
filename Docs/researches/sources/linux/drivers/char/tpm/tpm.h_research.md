# Research: sources/linux/drivers/char/tpm/tpm.h
## Purpose
This header is the local internal contract for the TPM subsystem implementation. It defines subsystem constants, TPM1 capability structures, common helper prototypes, and the internal APIs shared across the TPM core, protocol helpers, eventlog layer, and transport drivers.

## Important APIs/Data Structures
- Core constants such as `TPM_BUFSIZE`, `TPM_NUM_DEVICES`, timeout values, TPM error codes, and `TPM2_SPACE_BUFFER_SIZE`.
- TPM1 capability-related packed structures including `stclear_flags_t`, `permanent_flags_t`, `timeout_t`, `duration_t`, and `cap_t`.
- Prototypes for virtually every exported internal helper in this subset: chip registration, PM, eventlog, TPM1 commands, TPM2 commands, session setup, and resource-manager helpers.
- Externs `tpm_class`, `tpmrm_class`, `tpm_devt`, `tpm_fops`, `tpmrm_fops`, and `dev_nums_idr`.

## Control Flow
The header itself defines no runtime flow, but it encodes the subsystem layering. Transport drivers call chip allocation/registration helpers, userspace paths call transmit and PM helpers, and TPM1/TPM2-specific source files export protocol implementations through the declarations here. Inline helpers such as `tpm_msleep()` and stubbed `tpm_add_ppi()` / `tpm2_sessions_init()` also enforce config-dependent control flow at compile time.

## Dependencies
- Includes generic kernel facilities plus `<linux/tpm.h>` and `<linux/tpm_eventlog.h>`.
- Pulls in x86 CPU definitions conditionally for runtime quirks elsewhere.

## Integration Points
- Included by almost every source file in this subset.
- Acts as the bridge between generic kernel TPM public definitions and the driver's internal implementation.
- Config-guarded stubs keep callers simple across ACPI and TPM2-HMAC feature combinations.

## Risks
- Packed structure layouts must stay synchronized with TPM wire formats; mistakes would break command parsing and capability reads system-wide.
- The header aggregates many cross-file declarations, so stale prototypes can create silent mismatches if implementations evolve.
- Internal constants like `TPM_BUFSIZE` and `TPM2_SPACE_BUFFER_SIZE` directly constrain buffer sizing and user-visible limits.

## Test/Build Signals
- Successful compilation of the directory is a strong signal that the declarations here match implementations.
- Config toggles such as `CONFIG_ACPI` and `CONFIG_TCG_TPM2_HMAC` are explicitly reflected in the inline fallback APIs, so matrix builds are valuable.
