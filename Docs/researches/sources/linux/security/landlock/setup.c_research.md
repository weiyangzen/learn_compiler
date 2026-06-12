# Research: sources/linux/security/landlock/setup.c

## Purpose
Initializes the Landlock LSM, registers LSM blob sizes, computes errata bits, installs hooks, initializes audit IDs, and marks Landlock ready.

## Important APIs and Data Structures
- `landlock_initialized` gates behavior that should only run after setup.
- `landlock_lsmid` registers name and LSM ID.
- `landlock_blob_sizes` declares credential, file, inode, and superblock blob sizes.
- `landlock_errata` stores the computed errata bitmask.
- `DEFINE_LSM(LANDLOCK_NAME)` registers the init function and blob sizes.

## Control Flow
`landlock_init()` computes errata, adds credential/task/filesystem/network hooks, initializes audit IDs, sets `landlock_initialized`, logs readiness, and returns success. `compute_errata()` walks `landlock_errata_init[]`, skips entries newer than `landlock_abi_version`, and sets bit positions by erratum number.

## Dependencies
Depends on LSM framework, local hook registration headers, errata list, ID initialization, and UAPI LSM IDs.

## Integration Points
Central entry point connecting all Landlock subsystems. Blob sizes are consumed by `cred.h` and `fs.h`; hooks are implemented across `cred.c`, `fs.c`, `net.c`, and task code outside this subset.

## Risks
Hook registration order matters for complete enforcement. Errata computation relies on `__has_include` support and warns on duplicate bits or future ABI entries. `landlock_initialized` is checked by filesystem teardown paths.

## Test/Build Signals
Boot log should include `landlock: Up and running.` when enabled in `CONFIG_LSM`. Build should validate blob-size declarations against included structures. Runtime ABI reporting should expose the computed errata bitmask.
