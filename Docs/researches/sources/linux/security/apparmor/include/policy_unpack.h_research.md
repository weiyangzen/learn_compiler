# Research: sources/linux/security/apparmor/include/policy_unpack.h

## Purpose
This header declares the serialized policy loading interface. It defines load entries, packed type codes, unpack cursor state, raw load-data lifetime, and KUnit-visible unpack helpers.

## Important APIs/data structures
`struct aa_load_ent` groups a new profile, old profile, rename target, namespace name, and list node for load transactions. Packed flags and modes describe serialized profile attributes. `enum aa_code` defines the typed wire format: integers, names, strings, blobs, structs, lists, and arrays. `struct aa_ext` is the cursor over a serialized profile buffer. `struct aa_loaddata` stores raw policy payload, compression metadata, ABI, hash, namespace, revision, apparmorfs dentries, and two refcounts: inode/filesystem refs and profile refs.

## Control flow
Policy loading allocates `aa_loaddata`, calls `aa_unpack()` to fill a list of load entries, then commits or frees entries. Raw data can be reference-counted by profiles and apparmorfs inodes independently. When the profile refcount drops, profile rawdata filesystem entries are removed; when inode refs drop, the payload can be freed.

## Dependencies
It depends on Linux list, kref, dcache, and workqueue types. It forward-declares `aa_ns` and `aa_profile` to describe load data without pulling in all policy headers.

## Integration points
`apparmorfs.h` uses `aa_loaddata` for raw policy export. `crypto.h` hashing and `policy_compat.h` ABI mapping are natural users during unpack. `policy.h` profiles can retain raw data and hashes loaded through this interface.

## Risks
The serialized format is type-tagged and bounds-sensitive; unpack helpers must reject malformed or truncated payloads. Dual refcounting can leak or prematurely free raw data if inode and profile lifetimes are confused. Compression metadata must accurately describe whether `data` is compressed or plain.

## Test/build signals
Build signals include KUnit exports when `CONFIG_KUNIT` is enabled. Runtime signals include successful policy load/replace/remove transactions, correct raw-data apparmorfs lifetime, hash/ABI reporting, and rejection of malformed packed streams.
