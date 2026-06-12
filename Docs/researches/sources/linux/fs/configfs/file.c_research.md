# Research: sources/linux/fs/configfs/file.c

## Purpose
This file implements configfs regular and binary attribute file operations. It routes reads and writes to client-provided `show`, `store`, `read`, and `write` callbacks while managing buffers, module references, and teardown synchronization.

## Important APIs/Data Structures
- `struct configfs_buffer` stores per-open state: text page, binary buffer, position, callback pointers, target item, owner module, mutex, and read/write mode flags.
- `SIMPLE_ATTR_SIZE` caps text attributes at 4096 bytes.
- `configfs_file_operations` and `configfs_bin_file_operations` provide VFS operations for text and binary attributes.
- `configfs_create_file()` and `configfs_create_bin_file()` add attribute dirents under an item directory.

## Control Flow
Open allocates a `configfs_buffer`, takes the fragment read lock, rejects dead fragments, resolves the parent item and attribute, pins the attribute owner module, validates file mode against inode permissions and callback availability, and stores the buffer in `file->private_data`.

Text reads lazily fill a page via `attr->show()` and copy to the iterator. Text writes copy a whole input buffer, NUL-terminate it, and call `attr->store()`. Binary reads first ask the callback for size with a NULL buffer, allocate a vmalloc buffer, fill it, and stream it to userspace. Binary writes grow a vmalloc buffer as writes arrive and call the binary `write()` callback on release.

## Dependencies
It depends on configfs dirents and fragments from `configfs_internal.h`, public configfs attribute definitions, Linux iterator copy helpers, module refcounting, and VFS file operation infrastructure.

## Integration Points
`dir.c` calls the create helpers when populating item attributes. Client subsystems provide the callbacks through `config_item_type` attribute arrays. Fragment synchronization integrates with rmdir/unregister paths that set `frag_dead`.

## Risks
Partial writes to text attributes are unsupported by design, so clients must expect whole-value writes. Binary files disallow switching read and write modes per open to avoid ambiguous callback behavior. Callback invocation after item removal is prevented by `frag_sem`; any bypass would be a use-after-free risk.

## Test/Build Signals
Tests should cover readable, writable, read-only, and write-only attributes; callbacks missing despite permissions; text output over 4096 bytes returning `-EIO`; binary max-size enforcement; open files during rmdir; and module refcount behavior during active opens.
