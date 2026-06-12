# Research: sources/linux/fs/hostfs/hostfs.h

## Purpose
This header defines the shared ABI between the hostfs kernel VFS implementation and UML host-side syscall wrappers.

## Important APIs and Data Structures
`struct hostfs_timespec`, `struct hostfs_iattr`, and `struct hostfs_stat` carry timestamps, setattr requests, and stat metadata across the kernel/user helper boundary. The header declares wrappers for stat, access, open, directory iteration, read/write, seek, fsync, create, setattr, symlink, unlink, mkdir, rmdir, mknod, link, readlink, rename, renameat2-style rename, and statfs.

## Control Flow
`hostfs_kern.c` builds host paths and calls these helper functions instead of issuing host syscalls directly. `hostfs_user.c` implements the declarations using libc/syscall interfaces and negative errno returns. `hostfs_user_exp.c` exports the same symbols for GPL users inside the UML build.

## Dependencies
The header depends on UML OS definitions from `<os.h>` and generated attribute-bit offsets from `<generated/asm-offsets.h>`. It also uses Linux/UML types such as `uid_t`, `gid_t`, and `loff_t`.

## Integration Points
This is the contract that lets the VFS side remain kernel-shaped while the host operation side remains syscall-shaped. It is included by all three hostfs source files in this work item.

## Risks
Structure layout must stay consistent with generated `HOSTFS_ATTR_*` bits and the code that fills or consumes these structs. Return values follow negative errno conventions; a helper accidentally returning raw `errno` would invert error behavior.

## Test and Build Signals
Build signals include successful compilation of both kernel and user helper objects against the shared prototypes. Runtime signals include correct propagation of stat metadata, chmod/chown/truncate/time changes, directory offsets, and statfs values from the host into the UML guest.
