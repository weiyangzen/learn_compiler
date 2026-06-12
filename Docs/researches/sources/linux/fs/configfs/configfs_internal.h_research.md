# Research: sources/linux/fs/configfs/configfs_internal.h

## Purpose
This header defines configfs internal state and cross-file interfaces. It is the private contract among configfs directory, inode, file, symlink, mount, and item implementation files.

## Important APIs/Data Structures
- `struct configfs_fragment` contains a reference count, read/write semaphore, and `frag_dead` flag used to coordinate active attribute I/O with item teardown.
- `struct configfs_dirent` represents configfs tree entries, including children, links, backing element, mode, dentry, persistent attributes, lockdep depth, and fragment pointer.
- `CONFIGFS_*` type flags distinguish root, directories, item attributes, binary attributes, links, default groups, dropping groups, mkdir races, and creating hierarchies.
- Inline helpers convert dentries to `config_item`, attributes, binary attributes, and manage dirent references.

## Control Flow
The header itself has no runtime control flow, but its inline functions are central to lifetime handling. `configfs_get_config_item()` safely takes an item reference only when the dentry is still hashed. `configfs_put()` drops dirent references and calls `release_configfs_dirent()` when the count reaches zero.

## Dependencies
It depends on list, spinlock, slab, VFS dentry/inode concepts, and public configfs types from `<linux/configfs.h>` included by implementation files.

## Integration Points
All configfs implementation files share this header. External client modules see the public configfs API, while this header keeps the internal `configfs_dirent` and fragment mechanics private.

## Risks
Dirent flags encode concurrency state; incorrect flag combinations can expose partially initialized groups or permit removal while linked/dependent. Fragment references must be paired, as attribute files rely on `frag_sem` and `frag_dead` to avoid callbacks after item removal.

## Test/Build Signals
Build signals include no duplicate declarations and successful linking of all configfs objects. Runtime signals include correct refcount behavior under lookup, readdir, mkdir/rmdir, symlink/unlink, and open attribute files during unregister.
