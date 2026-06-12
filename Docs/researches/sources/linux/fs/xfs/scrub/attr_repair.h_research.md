# Research: sources/linux/fs/xfs/scrub/attr_repair.h

## Purpose
This header exposes the small public interface for extended attribute repair helpers that are needed outside `attr_repair.c`.

## Important APIs and Data Structures
- `struct xrep_tempexch` is forward-declared for tempfile exchange state.
- `xrep_xattr_swap` exchanges rebuilt temporary xattrs with the target inode.
- `xrep_xattr_reset_fork` removes and resets the target inode attr fork.
- `xrep_xattr_reset_tempfile_fork` removes and resets the tempfile attr fork.

## Control Flow
Callers include this header when they need to reset attr forks or perform the final attr fork exchange. The implementation handles transaction, inode fork, and tempfile details internally.

## Dependencies
The declarations depend on `struct xfs_scrub` and `struct xrep_tempexch` being available to the including source. Implementation dependencies are in `attr_repair.c`.

## Integration Points
The header bridges xattr repair with tempfile exchange and other repair modules that must clean up attr forks after swapping or zapping metadata.

## Risks
These functions expect specific lock and transaction states documented in the implementation; the header does not encode those preconditions. Incorrect callers could reset a fork while blocks remain mapped or while inodes are not joined properly.

## Test and Build Signals
Compile coverage ensures callers agree on signatures. Runtime coverage comes from xattr repair paths that swap rebuilt attrs and clean both target and temporary forks.
