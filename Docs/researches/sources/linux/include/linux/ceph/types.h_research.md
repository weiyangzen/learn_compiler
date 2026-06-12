# Research: sources/linux/include/linux/ceph/types.h

## Purpose
Provides small common Ceph kernel types that are needed by multiple higher-level headers without pulling in the full client implementation.

## Important APIs/Data Structures
- `struct ceph_vino` pairs inode number and snapshot id, representing a versioned inode identity.
- `struct ceph_cap_reservation` tracks reserved and used capability counts.
- Includes CephFS, fragment, and hash definitions so common consumers see layout, snapshot, and hashing constants.

## Control Flow
No runtime control flow is defined. The structures are embedded or passed by value in CephFS and OSD request paths.

## Dependencies
Includes networking/basic type headers plus `ceph_fs.h`, `ceph_frag.h`, and `ceph_hash.h`.

## Integration Points
`ceph_vino` appears in data request construction, especially APIs that need an inode/snapshot pair. Capability reservation bookkeeping integrates with MDS cap management built around `ceph_fs.h` constants.

## Risks
This header is a common include, so dependency cycles are the primary risk. Adding large dependencies here can expand rebuilds or create circular includes. `ceph_vino` snapshot values must use the special snap constants from `rados.h` consistently.

## Test/Build Signals
Build signals are include-cycle or incomplete-type failures in Ceph clients. Behavioral validation comes indirectly through inode lookup, snapshot read/write, and cap reservation paths.
