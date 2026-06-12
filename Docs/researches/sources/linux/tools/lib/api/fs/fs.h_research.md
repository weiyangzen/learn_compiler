# Research: sources/linux/tools/lib/api/fs/fs.h

## Purpose
This public header declares libapi filesystem discovery and simple file read/write helpers.

## Important APIs/Data Structures
- Provides a fallback `PATH_MAX` of 4096.
- `FS(name)` macro declares `name__mountpoint()`, `name__mount()`, and `name__configured()` for sysfs, procfs, debugfs, tracefs, hugetlbfs, and bpf_fs.
- Declares cgroup mount discovery and filename/procfs/sysfs/sysctl helper functions.

## Control Flow
- Header has no runtime control flow; it exposes the function contracts implemented in `fs.c` and `cgroup.c`.
- Comments define cache semantics: first successful mountpoint lookup is reused, and a first lookup miss remains a miss for future `mountpoint()` calls.

## Dependencies
- Includes `<stdbool.h>` and `<unistd.h>` for bool and size-related system declarations.
- Implementations depend on Linux pseudo-filesystem behavior.

## Integration Points
- Installed as `include/api/fs/fs.h` by the libapi makefile.
- Used by CPU, tracing, and other tooling code that should not duplicate mountpoint discovery.

## Risks
- API exposes simple integer status without detailed typed errors for some functions; callers need implementation knowledge for `-1` versus negative errno.
- Cache semantics mean callers cannot force refresh through this public API.
- No nullability annotations on output pointers.

## Test/Build Signals
- Compile signal: consumers can include this header and link with libapi.
- Tests should validate declarations match `fs.c`/`cgroup.c` and that installed headers are sufficient for external builds.
