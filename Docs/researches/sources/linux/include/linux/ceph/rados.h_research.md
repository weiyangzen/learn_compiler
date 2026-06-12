# Research: sources/linux/include/linux/ceph/rados.h

## Purpose
Defines RADOS shared constants and packed wire structures for fsids, snapshots, timestamps, placement, OSD map flags, OSD operation codes, operation flags, watch/copy/backoff enums, and individual OSD op payloads.

## Important APIs/Data Structures
- `struct ceph_fsid`, `ceph_fsid_compare()`, `ceph_snapid_t`, and special snap IDs.
- `ceph_timespec`, `ceph_pg_v1`, `ceph_object_layout`, and `ceph_eversion` are packed protocol records.
- OSD state/map flags describe cluster and pool behavior.
- `__CEPH_FORALL_OSD_OPS()` generates `CEPH_OSD_OP_*` enum values and names.
- Helpers classify op type/mode: lock, data, attr, exec, pg, multi, read, modify, subop.
- `struct ceph_osd_op` is the packed per-operation wire descriptor.

## Control Flow
Higher-level OSD requests choose opcodes through the enum, classify them for read/write and payload handling, fill the matching union member in `ceph_osd_op`, and send it in an OSD message.

## Dependencies
Includes `msgr.h` for entity/message foundations and relies on kernel endian types and error numbers.

## Integration Points
`osd_client.h` mirrors many operation fields in runtime request structures and serializes them to this packed form. `osdmap.h` uses pool/PG constants and OSD state flags.

## Risks
The opcode table is a compatibility contract. The duplicate `COPY_FROM` entry and special `CALL` read-mode exception mean callers should use helpers instead of raw bit tests. Packed union selection must match opcode or peers decode garbage.

## Test/Build Signals
Build signals are enum or struct mismatches in OSD code. Runtime tests should validate op-name tables, read/write classification, watch/copy flags, and wire encoding for every op family used by the client.
