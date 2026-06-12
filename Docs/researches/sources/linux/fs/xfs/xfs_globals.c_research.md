# Research: sources/linux/fs/xfs/xfs_globals.c

## Purpose
This file defines global XFS tunables and debug/runtime globals. It supplies default, minimum, and maximum values for sysctl-style parameters and initializes global behavior flags.

## Important APIs and Data Structures
- `xfs_param_t xfs_params` contains tunable ranges for panic mask, error level, sync daemon timer, inherited inode flags, rotor step, filestream timer, and blockgc timer.
- `struct xfs_globals xfs_globals` contains log recovery delay, mount delay, assert behavior, debug-only pwork/larp settings, and btree bulk-load slack defaults.

## Control Flow
The file has no runtime control flow beyond static initialization. Conditional compilation sets `bug_on_assert` according to `XFS_ASSERT_FATAL` and debug-only fields under `DEBUG`.

## Dependencies
The file includes `xfs_platform.h` and `xfs_error.h`, which provide type definitions, panic tag masks, error levels, and conditional debug symbols used in the initializers.

## Integration Points
Other XFS code reads `xfs_params` even when sysctl support is disabled. Mount, error, allocation, filestream, blockgc, debug, and btree bulk-load code consult these values to determine default behavior and limits.

## Risks
Changing defaults can alter filesystem-wide behavior, including error verbosity, inherited inode flags, filestream association lifetime, background garbage collection timing, and assert handling. Timer units differ: most are centiseconds, while `blockgc_timer` is seconds.

## Test and Build Signals
Tests should verify sysctl registration or fallback consumers see the expected defaults and bounds. Debug and non-debug builds should both compile, with only debug fields initialized under `DEBUG`.
