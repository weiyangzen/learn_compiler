# Research: sources/linux/fs/sysfs/sysfs.h

## Purpose
`sysfs.h` is the internal header shared by the sysfs implementation files. It exposes only the cross-file symbols needed inside `fs/sysfs/`.

## Important APIs/data structures
The header declares `sysfs_root_kn` from `mount.c`, `sysfs_symlink_target_lock` and `sysfs_warn_dup()` from `dir.c`, file creation helpers `sysfs_add_file_mode_ns()` and `sysfs_add_bin_file_mode_ns()` from `file.c`, and `sysfs_create_link_sd()` from `symlink.c`.

## Control flow
There is no runtime control flow in the header. Its role is compile-time coupling between sysfs modules. `dir.c`, `file.c`, `group.c`, `mount.c`, and `symlink.c` include it to share internal declarations without exposing them as public kernel APIs.

## Dependencies
It includes `<linux/sysfs.h>` for public sysfs types such as `struct attribute`, `struct bin_attribute`, and kernfs-related declarations used by sysfs APIs.

## Integration points
`group.c` depends on the lower-level add-file helpers declared here. `symlink.c` and `group.c` rely on the directory lifetime lock. `dir.c` and `symlink.c` use the root kernfs node initialized by `mount.c`.

## Risks
Because this header defines internal boundaries, adding public-only declarations here can hide layering problems. Missing declarations produce build failures, while mismatched prototypes can break cross-file calls in subtle ways if not caught by the compiler.

## Test/build signals
The primary signal is successful compilation of all sysfs objects. Link-time failures for internal helpers indicate declarations or object-list mismatches.
