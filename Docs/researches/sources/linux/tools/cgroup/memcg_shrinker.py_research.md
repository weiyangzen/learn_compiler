# Research: sources/linux/tools/cgroup/memcg_shrinker.py

## Purpose
`memcg_shrinker.py` reports shrinkers with non-zero object counts by memory cgroup, sorted by the largest counts first.

## Important APIs/Data Structures
`scan_cgroups()` builds an inode-to-path map by walking `/sys/fs/cgroup/`. `scan_shrinkers()` walks debugfs shrinker directories and reads each `count` file into `(count, shrinker, memcg_ino)` tuples.

## Control Flow
`main()` parses an optional line count, scans cgroups and shrinkers, sorts shrinker records descending by count, maps memcg inode numbers to cgroup paths, and prints non-zero records until the optional limit is reached.

## Dependencies
The script depends on Python 3, cgroupfs at `/sys/fs/cgroup/`, shrinker debugfs at `/sys/kernel/debug/shrinker/`, and permission to read debugfs count files.

## Integration Points
It provides a quick userspace view into kernel shrinker pressure by cgroup, useful for memory controller diagnostics.

## Risks
Debugfs may be unavailable or mounted elsewhere. Cgroups can be removed between scans, producing `unknown` inode output. File format assumptions are minimal but depend on `count` lines beginning with inode and count fields.

## Test/Build Signals
No build step exists. Runtime validation is successful output with counts and cgroup paths on a kernel exposing shrinker debugfs.
