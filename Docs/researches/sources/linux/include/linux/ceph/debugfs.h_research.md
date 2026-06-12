# Research: sources/linux/include/linux/ceph/debugfs.h

## Purpose
Declares debugfs lifecycle hooks for the Ceph client subsystem.

## Important APIs/Data Structures
- `ceph_debugfs_init()` and `ceph_debugfs_cleanup()` manage global debugfs setup.
- `ceph_debugfs_client_init(struct ceph_client *)` and `ceph_debugfs_client_cleanup(struct ceph_client *)` manage per-client debugfs entries.
- Uses the forward-declared Ceph client type from `types.h` context.

## Control Flow
Global init is expected during module/subsystem startup, client init during client creation, client cleanup during teardown, and global cleanup during module exit.

## Dependencies
Includes `linux/ceph/types.h`, which anchors Ceph basic types. Actual debugfs members are conditionally present in client structs under `CONFIG_DEBUG_FS`.

## Integration Points
Integrates with `libceph.h` where `struct ceph_client` contains debugfs dentries, and with monitor/OSD client debug entries when debugfs is enabled.

## Risks
Cleanup order matters: per-client entries must be removed before their owning client memory is destroyed. Implementations must gracefully compile or no-op when debugfs support is disabled.

## Test/Build Signals
Build signals include missing prototypes under debugfs-enabled builds. Runtime signals are creation/removal of Ceph debugfs files and absence of dangling entries after mount/unmount or client teardown.
