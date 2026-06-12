# Research: sources/linux/include/linux/vfsdebug.h

## Purpose
Defines VFS-specific debug assertion and warning macros, including inode-aware variants that dump inode state before triggering a bug or warning in debug builds.

## Important APIs/Data Structures
Exports `dump_inode`, `VFS_BUG_ON`, `VFS_WARN_ON`, `VFS_WARN_ON_ONCE`, `VFS_WARN_ONCE`, `VFS_WARN`, `VFS_BUG_ON_INODE`, and `VFS_WARN_ON_INODE`. Non-debug builds reduce these to compile-time validation forms where appropriate.

## Control Flow
VFS code wraps invariants in these macros. When debug support is active and a condition trips, inode variants call `dump_inode` with context and then use BUG/WARN infrastructure. Without debug support, conditions are compiled for validity without runtime checking.

## Dependencies
Includes `linux/bug.h` and forward-declares `struct inode`. It depends on generic BUG/WARN infrastructure and VFS inode dumping implementation.

## Integration Points
Used by filesystem and VFS core paths to express internal consistency checks with optional diagnostic context.

## Risks
BUG-style assertions can crash the kernel and should be reserved for unrecoverable invariants. Disabled builds may not catch runtime issues, so tests need debug configurations. Inode dump paths must avoid making corruption worse.

## Test/Build Signals
Build signals include debug and non-debug VFS configurations. Runtime validation is debug-kernel filesystem stress testing, warning coverage for recoverable invariants, and ensuring non-debug builds optimize checks away cleanly.
