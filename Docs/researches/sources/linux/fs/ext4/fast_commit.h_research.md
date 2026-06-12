# Research: sources/linux/fs/ext4/fast_commit.h

## Purpose
`fast_commit.h` defines the on-disk and in-memory contracts for ext4 fast commits. It is the shared schema that `fast_commit.c` uses to encode metadata deltas into the journal fast commit area and to decode them during recovery. The file explicitly notes that this header must remain byte-identical to the e2fsprogs copy, so it is both a kernel ABI header and a userspace filesystem-tool contract.

## Important APIs and Data Structures
The fast commit log is a sequence of tag-length-value records. `struct ext4_fc_tl` is the common on-disk TLV prefix with little-endian `fc_tag` and `fc_len` fields. Tag constants cover range additions and deletions, dentry operations, inode snapshots, padding, tails, and heads: `EXT4_FC_TAG_ADD_RANGE`, `EXT4_FC_TAG_DEL_RANGE`, `EXT4_FC_TAG_CREAT`, `EXT4_FC_TAG_LINK`, `EXT4_FC_TAG_UNLINK`, `EXT4_FC_TAG_INODE`, `EXT4_FC_TAG_PAD`, `EXT4_FC_TAG_TAIL`, and `EXT4_FC_TAG_HEAD`.

On-disk values include `struct ext4_fc_head` for feature flags and transaction id, `struct ext4_fc_add_range` for an inode plus serialized extent, `struct ext4_fc_del_range` for logical block deletion, `struct ext4_fc_dentry_info` for parent inode, target inode, and variable-length name, `struct ext4_fc_inode` for raw inode bytes, and `struct ext4_fc_tail` for transaction id and CRC.

Kernel-only structures provide runtime state. `struct ext4_fc_dentry_update` records queued create/link/unlink operations and stores a `name_snapshot`. `struct ext4_fc_stats` tracks commit counts, failures, skipped commits, block usage, timing, and per-reason ineligibility counts. `struct ext4_fc_alloc_region` and `struct ext4_fc_replay_state` drive replay-time block exclusion and modified-inode tracking. `tag2str()` maps tag ids to diagnostic names.

## Control Flow
This header contains no high-level control flow, but it constrains the control flow in `fast_commit.c`. Commit code emits a `HEAD` record, operation TLVs, and a `TAIL` record. Replay code scans the same TLV stream, validates lengths and CRCs, records affected physical regions, then dispatches by tag.

The ineligibility enums define why normal full journal commits must replace fast commits. The status enum differentiates successful, ineligible, skipped, and failed fast commit attempts for statistics and tracing.

## Dependencies
The file depends on ext4 and kernel type definitions available through including code: little-endian integer aliases, `ext4_lblk_t`, `ext4_fsblk_t`, `struct name_snapshot`, `struct list_head`, and `u64`. The kernel-only section is guarded by `__KERNEL__`, while the on-disk layout remains available to e2fsprogs.

## Integration Points
`fast_commit.c` consumes every structure and tag here. Other ext4 code calls tracking functions declared elsewhere but relies on these tags indirectly when marking operations eligible or ineligible. e2fsprogs depends on the exact byte layout for recovery and fsck support.

The `EXT4_FC_SUPPORTED_FEATURES` mask is currently zero, which makes feature negotiation strict: replay rejects unknown fast commit features.

## Risks
The largest risk is layout drift between kernel and e2fsprogs copies. Any change to field order, size, endian annotation, or tag meaning can corrupt replay interoperability. Variable-length records also make length validation critical; `fast_commit.c` must reject malformed dentry and inode lengths before interpreting data.

The misspelled "ineligiblity" comment is harmless, but the enum values themselves are ABI-like within debug statistics and must remain stable for code that indexes `fc_ineligible_reason_count`.

## Test and Build Signals
Build coverage comes from compiling `fs/ext4/fast_commit.c` and any users of the header. Runtime signals include successful fast commit mount operation, valid replay after crash testing, and readable fast commit statistics through `ext4_fc_info_show()`. Compatibility should also be checked by any e2fsprogs build or recovery test that includes the mirrored header.
