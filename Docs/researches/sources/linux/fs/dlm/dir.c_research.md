# Research: sources/linux/fs/dlm/dir.c

## Purpose

`dir.c` implements DLM directory ownership for resource names. The directory maps a resource-name hash to the node responsible for tracking the current master, and it provides the recovery-time protocol for rebuilding directory records from nodes that are masters of resources.

## Important APIs/data structures

- `dlm_hash2nodeid()` maps a 32-bit resource hash to a node id using the high hash bits and `ls_node_array`.
- `dlm_dir_nodeid()` returns the cached directory node recorded in an RSB.
- `dlm_recover_dir_nodeid()` recomputes `res_dir_nodeid` for a list of root resources after membership changes.
- `dlm_recover_directory()` rebuilds local directory records by asking other members for master resource names and applying `dlm_master_lookup()`.
- `dlm_copy_master_names()` fills an RCOM buffer with length-prefixed resource names for resources mastered locally but directory-owned by the requesting node.
- `struct dlm_dir_dump` tracks an in-progress chunked directory dump per requesting node.

## Control flow

Normal mapping is simple: `dlm_hash2nodeid()` returns the local node when the lockspace has one node, otherwise it uses `(hash >> 16) % ls_total_weight` as an index into the weighted node array. `find_rsb()` and master lookup code in `lock.c` use this result to decide where directory records live.

During recovery, `dlm_recover_directory()` skips work when `LSFL_NODIR` is set. Otherwise it iterates `ls_nodes`, asks each remote member for names with `dlm_rcom_names()`, parses the returned `be16 length + name` stream, and calls `dlm_master_lookup(..., DLM_LU_RECOVER_DIR, ...)` so the local directory records reflect the remote node's mastered resources. A zero length marks the end of a buffer chunk, while `0xFFFF` marks the end of a node's dump.

On the sender side, `dlm_copy_master_names()` holds `ls_masters_lock`, finds either the start of the master list or the entry after the last transmitted name, and emits only RSB names whose `dlm_dir_nodeid()` matches the requesting node. If the output buffer fills, it writes a zero-length continuation marker and retains dump context. At the end, it writes `0xFFFF`, logs counts, removes the dump context, and frees it.

## Dependencies

The file depends on `dlm_internal.h` for lockspace, member, and RSB definitions; `member.h` for member lists; `rcom.h` for recovery communication; `config.h` for directory mode; `memory.h` for allocation helpers; `recover.h` for recovery status; `util.h` for endian/message helpers; and `lock.h` for `dlm_master_lookup()` and RSB-table lookup.

## Integration points

- `lock.c` computes each resource's directory node through `dlm_hash2nodeid()` and stores it in `res_dir_nodeid`.
- Recovery orchestration calls `dlm_recover_dir_nodeid()` and `dlm_recover_directory()` as membership changes alter directory ownership.
- RCOM name requests call `dlm_copy_master_names()` to export local master names to a recovering directory node.
- `dlm_master_lookup()` is the authority that creates or fixes directory records during recovery.

## Risks

- `ls_node_array`, `ls_total_weight`, and membership state must be valid before hash mapping is used; a bad member view can route directory ownership incorrectly.
- Chunked dump context is keyed by requesting node and recovery sequence; stale or duplicated contexts are explicitly dropped, but protocol mismatches can abort a dump.
- The parser treats malformed lengths as `-EINVAL`; corrupted RCOM buffers stop recovery rather than attempting partial repair.
- `find_rsb_root()` falls back from rhashtable lookup to `ls_masters_list`, which is useful during recovery but relies on master-list consistency.

## Test/build signals

Build signals are normal DLM recovery builds with endian helpers and RCOM support. Runtime validation should include single-node mapping, weighted multi-node mapping, directory recovery with multiple chunks, malformed name-buffer rejection, and successful setting of `DLM_RS_DIR` after `dlm_recover_directory()`.

