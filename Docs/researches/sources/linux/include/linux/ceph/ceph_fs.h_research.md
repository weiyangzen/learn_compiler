# Research: sources/linux/include/linux/ceph/ceph_fs.h

## Purpose
Defines CephFS and shared Ceph wire-format constants for kernel/user interoperability: protocol versions, message types, monitor request payloads, MDS sessions and requests, inode replies, capabilities, leases, snapshots, locks, layouts, and quotas.

## Important APIs/Data Structures
- Protocol identifiers: `CEPH_OSDC_PROTOCOL`, `CEPH_MDSC_PROTOCOL`, `CEPH_MONC_PROTOCOL`.
- File layout structures: `ceph_file_layout_legacy`, `ceph_file_layout`, and `ceph_dir_layout`.
- Monitor and message records: `ceph_mon_request_header`, `ceph_mon_statfs`, `ceph_mon_command`, subscribe records, and `CEPH_MSG_*` IDs.
- MDS records: `ceph_mds_session_head`, `ceph_mds_request_head`, `ceph_mds_reply_inode`, cap/lease/snap/quota structures.
- Capability helpers declared as `ceph_flags_to_mode()` and `ceph_caps_for_mode()`.

## Control Flow
This header expresses protocol state through enums and packed records. Client code constructs request heads with op-specific unions, sends them as message fronts, then decodes reply heads, inode/cap records, lease records, and snap/quota payloads based on message type and operation code.

## Dependencies
Includes `msgr.h` for entity/message-layer types and `rados.h` for fsid, timestamps, snapshots, and OSD concepts. The `ceph_file_layout` runtime form depends on `struct ceph_string` for pool namespace references.

## Integration Points
Used by monitor client, MDS client, OSD client, CephFS inode/cap code, and user/kernel shared protocol readers. It bridges filesystem operations to message type numbers and packed little-endian wire structures.

## Risks
Packed little-endian structures are ABI-sensitive. Field duplication or version changes in request heads must remain compatible with peer decoders. Incorrect capability masks can cause stale cache use or unnecessary revocation. Layout conversion must preserve pool and stripe semantics.

## Test/Build Signals
Compile errors surface when protocol constants or packed struct fields diverge from users. Runtime signals include MDS op decode failures, wrong cap grants, layout validation failures, statfs errors, or incompatible message version handling.
