# Research: sources/linux/fs/dlm/dir.h

## Purpose

`dir.h` is the public header for DLM directory ownership helpers. It exposes the hash-to-directory mapping, recovery-time directory recomputation, full directory recovery, and the RCOM name-copy helper implemented in `dir.c`.

## Important APIs/data structures

- `dlm_dir_nodeid(struct dlm_rsb *rsb)` returns the directory node cached in an RSB.
- `dlm_hash2nodeid(struct dlm_ls *ls, uint32_t hash)` maps a resource hash to a lockspace member node id.
- `dlm_recover_dir_nodeid(struct dlm_ls *ls, const struct list_head *root_list)` recomputes directory node ids over a recovery root list.
- `dlm_recover_directory(struct dlm_ls *ls, uint64_t seq)` rebuilds directory records for a recovery sequence.
- `dlm_copy_master_names(...)` serializes master resource names into an outbound recovery buffer.

The header does not define new data structures; it relies on `struct dlm_ls`, `struct dlm_rsb`, and `struct list_head` declarations from surrounding DLM/kernel headers.

## Control flow

Including code calls these prototypes at three main points: resource lookup asks for a hash's directory node, recovery updates directory ownership across root resources, and RCOM handlers request chunks of locally mastered resource names. The header itself only declares the interface and include guard, so all behavioral control flow lives in `dir.c`.

## Dependencies

The declarations require DLM lockspace and RSB types to be visible to the including translation unit. Users of this header also need Linux list and integer types. In practice, source files include `dlm_internal.h` before or alongside `dir.h`.

## Integration points

- `lock.c` uses `dlm_hash2nodeid()` and `dlm_dir_nodeid()` in RSB lookup, master lookup, remove handling, and recovery-copy checks.
- Recovery code uses `dlm_recover_directory()` and `dlm_copy_master_names()` to synchronize directory records among members.
- `lockspace.c` includes this header because new lockspaces initialize directory-related lists and recovery state used by these APIs.

## Risks

- The header exposes low-level recovery helpers without documenting locking rules; callers must follow the locking expectations in `dir.c` and `lock.c`.
- `dlm_copy_master_names()` accepts raw buffers and lengths, so misuse by a caller can lead to malformed recovery messages even though the implementation bounds writes.
- Any signature changes ripple through resource lookup and recovery paths because directory ownership is central to master resolution.

## Test/build signals

Build signals are successful compilation of DLM files that include `dir.h`, especially `dir.c`, `lock.c`, and recovery RCOM code. Runtime signals come from tests that exercise resource lookup with and without directory mode and recovery sequences that request and consume name dumps.

