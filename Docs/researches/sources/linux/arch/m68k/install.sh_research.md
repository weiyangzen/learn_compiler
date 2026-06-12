# Research: sources/linux/arch/m68k/install.sh

## Purpose
Implements the m68k `make install` helper by rotating any existing `vmlinuz` and `System.map` in the target directory, copying in the newly built image and map, and flushing the writes with `sync`.

## Important APIs/Data Structures
- Script interface: positional arguments `$1` through `$4` carry the kernel version, image path, map path, and destination directory.
- File operations: `mv`, `cat`, `cp`, and `sync` form the entire operational surface.

## Control Flow
The script enables `set -e`, checks whether `$4/vmlinuz` and `$4/System.map` already exist, renames them to `.old` backups if present, writes the new kernel image into `$4/vmlinuz`, copies the map into `$4/System.map`, and then calls `sync`.

## Dependencies
- It depends on a POSIX shell plus standard file utilities `mv`, `cat`, `cp`, and `sync`.
- The caller must supply valid kernel image and `System.map` paths as arguments and a writable destination directory in `$4`.

## Integration Points
It integrates with the top-level kernel install flow rather than with runtime kernel subsystems.

## Risks
There is no argument validation or quoting around `$4`, so malformed paths or spaces would break the install flow. The script also overwrites the active boot artifacts in place after only a single `.old` rotation, which keeps the logic simple but limits rollback depth.

## Test/Build Signals
Useful signals are successful `make install` runs and correct placement of `vmlinuz`, `vmlinuz.old`, `System.map`, and `System.old` in the destination directory.
