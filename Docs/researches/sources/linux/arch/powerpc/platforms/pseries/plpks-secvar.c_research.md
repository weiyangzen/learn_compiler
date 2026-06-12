# Research: sources/linux/arch/powerpc/platforms/pseries/plpks-secvar.c

## Purpose
This file adapts PLPKS storage to the secure-variable framework used for secure boot keys and revocation databases on pseries. It decides whether the platform is in static or dynamic key-management mode and installs the corresponding `secvar_operations`.

## Important APIs/Data Structures
- `plpks_get_variable()` and `plpks_set_variable()`: secure-variable read/write adapters that translate UTF-8 names to UTF-16 and call PLPKS helpers.
- `plpks_get_sb_keymgmt_mode()`: reads the firmware-owned `SB_VERSION` variable to distinguish static from dynamic key management.
- `plpks_secvar_ops_static` / `plpks_secvar_ops_dynamic`: operation tables passed to `set_secvar_ops()`.
- Name lists `plpks_var_names_static` and `plpks_var_names_dynamic` define the user-visible variable set.

## Control Flow
`plpks_secvar_init()` runs as a pseries device initcall, refuses to register if PLPKS is unavailable, probes `SB_VERSION`, and installs either the static or dynamic operation table. Reads allocate a UTF-16 name buffer, call `plpks_read_os_var()`, normalize most failures to `-EIO`, and return size information through `data_size`. Writes require at least eight bytes for signed-update flags, split the flags from the payload, derive the PLPKS policy from the variable name, and call `plpks_signed_update_var()`.

## Dependencies
This file depends on the secure-variable framework in `asm/secvar.h`, PLPKS core APIs from `asm/plpks.h`, and UTF-8/UTF-16 conversion helpers from NLS. It also relies on PLPKS exposing firmware variables such as `SB_VERSION`.

## Integration Points
Its key integration point is `set_secvar_ops()`, which makes PLPKS-backed secure variables available to the generic secure-boot management path. It also indirectly depends on `plpks.c` having completed initialization and password setup.

## Risks
The code intentionally hides most read-side PLPKS errors behind `-EIO`, which simplifies user space but reduces diagnosability. Name conversion and size accounting are sensitive because secure-variable names are passed as UTF-8 while PLPKS expects UTF-16 lengths in bytes. The distinction between static and dynamic mode hinges on the presence and readability of one firmware variable.

## Test/Build Signals
The pseries device initcall is the build-time registration signal. Runtime signals include info logs when `SB_VERSION` read failures are unexpected and write-side propagation of raw PLPKS errors. Validation requires both PLPKS availability and the secure-variable framework being active on a pseries secure-boot configuration.
