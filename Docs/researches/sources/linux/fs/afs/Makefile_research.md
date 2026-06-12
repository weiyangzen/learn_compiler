# Research: sources/linux/fs/afs/Makefile

## Purpose
Lists the object files that compose the kernel AFS client object `kafs.o`.

## Important APIs/data structures
- `kafs-y` lists core AFS client objects, including the files in this work item plus directory, file, volume, server, RxRPC, security, validation, and xattr code.
- `kafs-$(CONFIG_PROC_FS) += proc.o` conditionally adds proc support.
- `obj-$(CONFIG_AFS_FS) := kafs.o` gates the composite object on Kconfig.

## Control flow
Kbuild links every `kafs-y` object into the composite module/built-in object when AFS is enabled, and conditionally adds `proc.o`.

## Dependencies
Depends on `CONFIG_AFS_FS` and `CONFIG_PROC_FS`. Object ordering exposes the internal module composition but symbol resolution is handled by kbuild.

## Integration points
The listed subset is only part of the object; files such as `internal.h`, `rxrpc.o`, `server.o`, and `volume.o` supply many dependencies referenced by this work item.

## Risks
Adding or removing AFS source files without updating this list can cause unresolved symbols or missing runtime behavior. Proc address-preference code depends on `proc.o` presence for user-facing access.

## Test/build signals
Build `fs/afs/` with `CONFIG_AFS_FS=m/y` and with proc enabled/disabled; the expected artifact is `kafs.o` or the `kafs` module.
