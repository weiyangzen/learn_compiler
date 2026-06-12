# Research: sources/linux/include/linux/ceph/ceph_hash.h

## Purpose
Declares Ceph string hash algorithms used for directory/object placement and exposes a type-dispatched hash helper.

## Important APIs/Data Structures
- `CEPH_STR_HASH_LINUX` identifies the Linux dcache hash variant.
- `CEPH_STR_HASH_RJENKINS` identifies the Robert Jenkins hash variant.
- `ceph_str_hash_linux()` and `ceph_str_hash_rjenkins()` compute concrete hashes.
- `ceph_str_hash(type, s, len)` selects an algorithm by type.
- `ceph_str_hash_name(type)` returns a diagnostic name.

## Control Flow
Consumers pass an algorithm identifier from layouts or maps into `ceph_str_hash()`. The implementation, outside this header, dispatches to a concrete hash and returns a stable unsigned value used by higher-level placement or directory-fragment logic.

## Dependencies
This header has no includes and relies on basic C types. It is included by `types.h` and indirectly by CephFS layout and fragment users.

## Integration Points
Directory layout fields in `ceph_fs.h` refer to these IDs. Fragment containment in `ceph_frag.h` typically receives hash values produced from names using this API.

## Risks
Hash algorithm mismatches change placement, lookup routing, and directory fragment selection. The string length must match the intended byte sequence; NUL-terminated assumptions would be wrong for arbitrary names.

## Test/Build Signals
Compile failures show missing hash prototypes or constants. Behavioral tests should compare known hash vectors and verify layout-driven dispatch returns the same values as peer Ceph implementations.
