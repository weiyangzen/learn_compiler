# Research: sources/linux/security/landlock/setup.h

## Purpose
Declares global Landlock setup state shared by hook implementations and blob access helpers.

## Important APIs and Data Structures
- `landlock_abi_version` declares the supported ABI version.
- `landlock_initialized` indicates the LSM finished initialization.
- `landlock_errata` stores enabled errata bits.
- `landlock_blob_sizes` stores LSM security blob offsets/sizes.
- `landlock_lsmid` identifies the Landlock LSM to hook registration.

## Control Flow
Implementation files include this header to access setup state. `setup.c` defines and initializes most symbols; syscall code outside this subset defines or uses ABI information.

## Dependencies
Depends on `linux/lsm_hooks.h` for blob sizes and LSM ID types.

## Integration Points
Used by `cred.h`, `fs.h`, `net.h`, `ruleset` consumers, and setup-time hook registration.

## Risks
These globals are read throughout the LSM and some are `__ro_after_init`; initialization order must ensure blob offsets are valid before hooks use them. ABI version definition must remain consistent with syscall UAPI behavior.

## Test/Build Signals
Link-time checks catch missing definitions. Runtime signals include valid blob pointer arithmetic and correct Landlock ABI/errata reporting.
