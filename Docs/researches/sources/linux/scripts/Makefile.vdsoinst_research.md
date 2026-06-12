# Research: sources/linux/scripts/Makefile.vdsoinst

## Purpose
`Makefile.vdsoinst` installs vDSO shared objects and related files.

## Important APIs/data structures
It uses `vdso-install-y` declarations, destination install paths, and an install command that copies files with appropriate modes.

## Control flow
The makefile includes config and Kbuild helpers, expands architecture-provided vDSO install lists, creates destination directories, and installs each built vDSO artifact.

## Dependencies
It depends on architecture vDSO build outputs, install path variables, and standard install/copy tools.

## Integration points
Invoked by top-level vDSO install targets and architecture makefiles that populate `vdso-install-y`.

## Risks
Architecture-specific paths must match produced vDSO files. Incorrect install modes or destinations can break userspace discovery expectations.

## Test/build signals
A vDSO install target should copy the configured vDSO artifacts into the destination tree without rebuilding unrelated components.
