# Research: sources/linux/fs/fuse/backing.c

## Purpose
`backing.c` manages backing-file registrations for FUSE passthrough. It allows privileged userspace to map a FUSE backing id to a kernel `struct file`, enabling selected operations to bypass the daemon and operate on that backing file.

## Important APIs and Data Structures
The key data structure is `struct fuse_backing`, containing a backing `file`, captured `cred`, refcount, and RCU lifetime. APIs include `fuse_backing_files_init()`, `fuse_backing_files_free()`, `fuse_backing_open()`, `fuse_backing_close()`, `fuse_backing_lookup()`, `fuse_backing_get()`, and `fuse_backing_put()`. The connection stores entries in `fc->backing_files_map`, an IDR.

## Control Flow
Initialization creates the IDR. `fuse_backing_open()` requires passthrough support and `CAP_SYS_ADMIN`, rejects flags/padding, obtains the raw fd with `fget_raw()`, requires a regular non-directory file, checks stack depth against `fc->max_stack_depth`, allocates a `fuse_backing`, captures credentials with `prepare_creds()`, and allocates a cyclic positive id under `fc->lock`. `fuse_backing_close()` validates permission and id, removes the IDR entry, and drops the backing reference. Lookup runs under RCU, finds by id, and increments the refcount if still alive.

## Dependencies
The file depends on FUSE connection internals, Linux IDR APIs, file refcounting, credentials, RCU freeing, capability checks, and filesystem stack-depth accounting.

## Integration Points
`dev.c` exposes `FUSE_DEV_IOC_BACKING_OPEN` and `FUSE_DEV_IOC_BACKING_CLOSE`, which call these helpers. Other FUSE passthrough code can use `fuse_backing_lookup()` to translate ids into files for direct operations.

## Risks
Capability enforcement is deliberately strict because backing files are not yet fully visible to tools like `lsof`. Stack-depth checks prevent recursive filesystem loops. Refcount and RCU ordering are important: lookups must not use freed entries, and shutdown expects IDR entries to have refcount one.

## Test/Build Signals
Signals include passthrough ioctl tests, invalid fd/type/flag tests, capability-denial tests, backing close and shutdown leak checks, and builds with `CONFIG_FUSE_PASSTHROUGH` enabled and disabled.
