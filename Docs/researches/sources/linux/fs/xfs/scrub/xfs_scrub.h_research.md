# Research: sources/linux/fs/xfs/scrub/xfs_scrub.h

## Purpose
`xfs_scrub.h` is the public scrub ioctl gate for XFS. It exposes metadata scrub entry points when online scrub is configured and supplies `-ENOTTY` stubs otherwise.

## Important APIs/Data Structures
- `xfs_ioc_scrub_metadata(struct file *file, void __user *arg)` handles the single scrub ioctl path.
- `xfs_ioc_scrubv_metadata(struct file *file, void __user *arg)` handles vectorized scrub requests.
- When `CONFIG_XFS_ONLINE_SCRUB` is disabled, both names are macros returning `-ENOTTY`.

## Control Flow
This header selects at compile time between real function declarations and immediate ioctl rejection stubs. Runtime control flow lives in the implementation files outside this work item.

## Dependencies
It depends on `struct file`, user pointer annotations, `CONFIG_XFS_ONLINE_SCRUB`, and errno definitions. It is meant to be included by XFS ioctl dispatch code.

## Integration Points
The header connects VFS-facing ioctl handlers to the online scrub subsystem while allowing non-scrub builds to compile without linking scrub implementation objects.

## Risks
The macro stubs must match the declared function signatures closely enough for call sites to compile in both configurations. Any caller expecting side effects in a non-scrub build will only receive `-ENOTTY`.

## Test/Build Signals
Build both with and without `CONFIG_XFS_ONLINE_SCRUB`. Ioctl tests should assert scrub ioctls are rejected with `ENOTTY` in disabled builds and dispatched in enabled builds.
