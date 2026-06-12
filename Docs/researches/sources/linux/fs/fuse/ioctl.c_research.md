# Research: sources/linux/fs/fuse/ioctl.c

## Purpose
Implements FUSE ioctl forwarding, including restricted ioctl decoding, unrestricted server-driven retry with user iovecs, compat handling, fs-verity ioctl payload setup, and private ioctls used by VFS file attribute get/set.

## Important APIs and Data Structures
- `fuse_do_ioctl()` is the main ioctl engine and is exported with `EXPORT_SYMBOL_GPL`.
- `fuse_ioctl_common()`, `fuse_file_ioctl()`, and `fuse_file_compat_ioctl()` are the regular file-operation entry points.
- `fuse_send_ioctl()` wraps `fuse_simple_request()` for `FUSE_IOCTL` and translates inappropriate `-ENOSYS` results to `-ENOTTY`.
- `struct fuse_ioctl_in`, `struct fuse_ioctl_out`, `struct fuse_ioctl_iovec`, `struct iovec`, and `struct fuse_args_pages` carry the request header, retry description, userspace copy vectors, and temporary folio-backed payload buffers.
- `fuse_fileattr_get()` and `fuse_fileattr_set()` bridge VFS `fileattr` operations to `FS_IOC_GETFLAGS`, `FS_IOC_SETFLAGS`, `FS_IOC_FSGETXATTR`, and `FS_IOC_FSSETXATTR`.

## Control Flow
`fuse_ioctl_common()` rejects disallowed callers and bad inodes, then delegates to `fuse_do_ioctl()`. `fuse_do_ioctl()` builds a `FUSE_IOCTL` request, sets 32-bit/compat flags, allocates folios and an iovec page, and, in restricted mode, derives the initial input/output copy ranges from `_IOC_DIR()` and `_IOC_SIZE()`. fs-verity commands receive special handling because `FS_IOC_MEASURE_VERITY` and `FS_IOC_ENABLE_VERITY` have variable auxiliary buffers.

The function copies requested input iovecs from userspace into folios, sends the ioctl, and either copies output back or processes `FUSE_IOCTL_RETRY`. Retry is allowed only for unrestricted ioctls; the server's returned iovec array is decoded with old or current ABI rules, range-checked against `fc->max_pages`, and the request is rebuilt. Cleanup releases the iovec page and all allocated folios before returning either an error or `outarg.result`.

The private fileattr helpers open a temporary read-only FUSE file handle, send a fixed-size ioctl payload directly, reject retry replies, translate results into `struct file_kattr`, and release the temporary handle.

## Dependencies
Depends on core FUSE request helpers and state from `fuse_i.h`, Linux `uio` iterators, compat pointer conversion, VFS file attribute helpers, and fs-verity UAPI structures. It uses folio allocation/copy helpers and the FUSE connection's negotiated minor version and `max_pages`.

## Integration Points
This file is invoked by FUSE file operations and by VFS file attribute operations. It integrates with userspace FUSE servers through the `FUSE_IOCTL` protocol, including server-directed deep-copy retries for unrestricted ioctls. The fileattr path lets generic VFS ioctls operate even when the caller did not already hold a FUSE file handle.

## Risks
The retry protocol is sensitive to overflow, mismatched iovec ABI size, and malicious server-supplied pointers or lengths; the file explicitly checks these. Restricted ioctl mode intentionally forbids retry, so poorly encoded ioctls cannot be deeply copied. The compat paths can reject combinations that a 32-bit CUSE server cannot represent. Private fileattr operations assume the server does not return `FUSE_IOCTL_RETRY`; doing so is treated as `-EIO`.

## Test and Build Signals
Build signals include definitions for FUSE ioctl protocol structures, fs-verity constants, compat helpers, and `struct file_kattr`. Runtime signals include correct `-ENOTTY` behavior for unsupported ioctls, successful fs-verity payload sizing, no folio leaks on retry/error paths, and fileattr get/set passing through FUSE servers that implement the corresponding ioctls.
