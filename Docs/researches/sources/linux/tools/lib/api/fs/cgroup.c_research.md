# Research: sources/linux/tools/lib/api/fs/cgroup.c

## Purpose
This file locates a cgroup filesystem mountpoint for a requested subsystem, supporting cgroup v1 subsystem-specific mounts and cgroup v2 fallback.

## Important APIs/Data Structures
- Public function: `int cgroupfs_find_mountpoint(char *buf, size_t maxlen, const char *subsys)`.
- `struct cgroupfs_cache_entry` stores the last subsystem and mountpoint in a process-global cache.
- Parses `/proc/mounts` lines into device, mount path, filesystem type, and options.

## Control Flow
1. If the cache matches `subsys` and the cached path fits, copy it into `buf` and return success.
2. Open `/proc/mounts`; scan every mount line.
3. For `cgroup2`, remember its path as fallback.
4. For `cgroup`, search mount options for the requested subsystem with delimiter checks.
5. Cache the selected mountpoint, then copy it to the output buffer if nonempty and shorter than `maxlen`.

## Dependencies
- `/proc/mounts` availability.
- `fs.h` for `PATH_MAX` fallback and declaration.
- libc file parsing and allocation APIs.
- `<linux/stringify.h>` is included but not materially used in this file.

## Integration Points
- Provides cgroup mount discovery to Linux tools that need subsystem paths.
- Complements generic filesystem discovery in `fs.c`, but cgroup handling is specialized because v1 can have split hierarchies.

## Risks
- Cache is global and unsynchronized, so concurrent callers can race.
- `subsys` is copied into a 32-byte buffer with truncation; two long names sharing a prefix could collide in the cache.
- `strcpy(mountpoint, path)` assumes `/proc/mounts` paths fit `PATH_MAX`, which is bounded by local parsing but still lacks explicit length checks at copy points.
- The code does not unescape `/proc/mounts` escaped spaces, so paths with escapes are returned as encoded strings.

## Test/Build Signals
- Build signal: compiles into libapi fs object set.
- Runtime success returns `0` and fills `buf` with a mountpoint; missing subsystem or insufficient output length returns `-1`.
- Tests can use controlled `/proc/mounts` only through environment/container setup because the path is hard-coded.
