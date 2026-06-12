# Research: sources/linux/include/linux/psp-sev.h

## Purpose
Defines the AMD Secure Encrypted Virtualization and SEV-SNP firmware command ABI used by kernel PSP/SEV code and external SEV command users.

## Important APIs/Data Structures
The header defines SEV and SNP policy masks, `enum sev_state`, `enum sev_cmd`, many packed command buffers such as `sev_data_launch_start`, `sev_data_snp_launch_update`, `sev_data_snp_init_ex`, and `sev_platform_init_args`. APIs include `sev_platform_init()`, `sev_platform_status()`, `sev_issue_cmd_external_user()`, guest activate/deactivate/decommission, `sev_do_cmd()`, SNP page helpers, and policy/feature helpers.

## Control Flow
Callers fill a command-specific packed structure, issue a firmware command through PSP, and receive firmware status through an error pointer. `CONFIG_CRYPTO_DEV_SP_PSP` selects real implementations; otherwise calls return `-ENODEV`, allocation returns `NULL`, and copy helpers return `ERR_PTR(-EINVAL)`.

## Dependencies
Includes `uapi/linux/psp-sev.h` and relies on kernel bit macros, packed layout, file handles, GFP flags, user pointers, and PSP firmware command handling.

## Integration Points
KVM SEV guests, PSP device code, SNP RMP/page lifecycle code, firmware update flows, and userspace SEV device ioctls integrate through these ABI definitions.

## Risks
Packed structure layout is firmware ABI and must not drift. Physical addresses, lengths, ASIDs, policies, and guest context pages are security-critical. Disabled stubs require robust feature probing.

## Test/Build Signals
Build with and without `CONFIG_CRYPTO_DEV_SP_PSP`; SEV/SNP KVM tests, firmware command error-path tests, and ABI layout checks are important.
