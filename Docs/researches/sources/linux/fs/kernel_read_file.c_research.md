# Research: sources/linux/fs/kernel_read_file.c

## Purpose
`kernel_read_file.c` provides helper APIs for safely reading regular file contents into kernel memory. It centralizes size checks, optional buffer allocation, write-denial during reads, and LSM pre/post-read hooks for callers that load firmware, modules, policies, or other kernel-consumed file content.

## Important APIs and Data Structures
The main API is `kernel_read_file(struct file *file, loff_t offset, void **buf, size_t buf_size, size_t *file_size, enum kernel_read_file_id id)`. Wrappers are `kernel_read_file_from_path`, `kernel_read_file_from_path_initns`, and `kernel_read_file_from_fd`. All are exported GPL symbols.

Important inputs are the caller-owned or auto-allocated buffer pointer, optional full file size output, the offset for chunked reads, and `enum kernel_read_file_id`, which identifies the content type to security hooks.

## Control Flow
`kernel_read_file` validates partial-read constraints, requires a regular file, calls `deny_write_access`, reads `i_size`, rejects empty or overly large files, and ensures whole-file callers provided enough capacity. It calls `security_kernel_read_file`, stores `file_size` if requested, allocates with `vmalloc` when `*buf` is null, and loops with `kernel_read` until `buf_size` or EOF.

For whole-file reads, it verifies the final position matches the original file size and calls `security_kernel_post_read_file`. On errors after auto-allocation, it frees the buffer and clears `*buf`. All exits release write denial with `allow_write_access`.

Path wrappers open a file from the current namespace or init task root, delegate to `kernel_read_file`, then `fput`. The fd wrapper validates the descriptor and read mode through the fd cleanup helper before delegating.

## Dependencies
The file depends on Linux VFS file/inode APIs, fd helpers, namespace root access through `fs_struct`, LSM hooks from `linux/security.h`, `vmalloc/vfree`, and `kernel_read`.

## Integration Points
Callers elsewhere in the kernel use these exported helpers instead of open-coding file loading. LSMs integrate through `security_kernel_read_file` and `security_kernel_post_read_file`, and VFS write serialization integrates through `deny_write_access`/`allow_write_access`.

## Risks
Chunked reads are allowed only when the caller supplies both a buffer and `file_size`; content can still change between chunked calls despite write denial scope being per call. Whole-file reads depend on stable `i_size` and fail with `-EIO` if fewer bytes are read. Pointer arithmetic on `void *` relies on compiler support used in kernel code. Auto-allocation uses `i_size`, bounded by `SSIZE_MAX`.

## Test/Build Signals
Build signals include exported symbol users compiling with current prototypes. Runtime signals include reading from path, init namespace path, and fd; rejecting non-regular files, empty files, write-denial failures, oversized files, too-small buffers, invalid offsets, unreadable fds, LSM denial, and successful auto-allocation cleanup on later read errors.
