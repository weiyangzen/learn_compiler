# Research: sources/linux/fs/ceph/mdsmap.c

## Purpose

`mdsmap.c` decodes CephFS MDS map payloads into the client-side `struct ceph_mdsmap`, selects usable MDS ranks, destroys decoded maps, and reports whether the MDS cluster is available for client metadata operations.

The implementation intentionally ignores many server-side map fields the kernel client does not need, while carefully skipping them to keep the decode cursor synchronized across MDS map encoding versions.

## Important APIs/Data Structures

- `ceph_mdsmap_get_random_mds()` chooses a random rank that is up and preferably not laggy. It falls back to laggy up ranks only when no non-laggy candidate exists.
- `ceph_mdsmap_decode()` parses a wire MDS map using `struct ceph_mds_client` context and a messenger-version flag. It allocates and fills `struct ceph_mdsmap`, `m_info[]`, export target arrays, data pool arrays, fs name, laggy/damaged/enabled flags, max file/xattr sizes, and rank counts.
- `ceph_mdsmap_destroy()` frees per-rank export targets, rank info, data pools, fs name, and the map object.
- `ceph_mdsmap_is_cluster_available()` checks that the map is enabled, not damaged, not entirely laggy, and has at least one active MDS rank.
- Internal macros `__decode_and_drop_type`, `__decode_and_drop_set`, `__decode_and_drop_map`, and helper `__decode_and_drop_compat_set()` skip unneeded encoded fields safely.

## Control Flow

Random rank selection counts ranks whose state is positive and whose laggy flag is acceptable for the current pass. It then chooses an index with `get_random_u32_below()` and scans to the selected candidate. The public wrapper first excludes laggy ranks, then repeats while ignoring laggy status if necessary.

Map decode starts by reading the MDS map version and optional bounded map length. It decodes epoch fields, session timeouts, max file size, requested and active MDS counts, and chooses `possible_max_rank` as the max of active count and max MDS count. It allocates `m_info` for that rank range.

For each active MDS info entry, the decoder reads the global id, info version/length, rank name, rank id, incarnation, state, address or address vector, laggy timestamp, and export targets. Invalid negative/out-of-range ranks and non-positive states are ignored after warning/debug output. Valid entries populate `m_info[rank]`.

After rank info, the decoder reads data pools and the CAS pool, marks maps after epoch 1 as enabled, and then processes extended map fields by encoding version. It skips compatibility sets, metadata pool, timestamps, tableserver, in/inc/up/failed/stopped sets, snap and inline flags, optional fs name, damaged set, balancer fields, required client features, and max xattr size. The `in` set is used to count laggy ranks and can enlarge `possible_max_rank`.

For map encoding version 8 or newer, the decoded fs name is validated against the mount namespace. Older maps are treated as disabled and assigned `CEPH_OLD_FS_NAME`. Any corrupt decode path frees partial allocations and returns an error pointer.

Availability checks are simple: disabled maps, damaged maps, and maps where all active MDSes are laggy are unavailable; otherwise the function scans for at least one `CEPH_MDS_STATE_ACTIVE` rank.

## Dependencies

The file uses Linux allocation, random, bug, error-pointer, and type helpers. Ceph dependencies include messenger address decoding, generic Ceph decode helpers, MDS state names/constants, client logging, mount namespace matching, and `struct ceph_mds_client`/`struct ceph_mdsmap` definitions from local headers.

It depends on `mds_client.h` primarily for MDS client context and on `super.h` for mount options and namespace validation.

## Integration Points

- `ceph_mdsc_handle_mdsmap()` in `mds_client.c` calls `ceph_mdsmap_decode()`, swaps the resulting map into `mdsc->mdsmap`, updates max file size, and drives reconnect/session changes.
- Request routing in `mds_client.c` calls `ceph_mdsmap_get_random_mds()`, `ceph_mdsmap_get_state()`, `ceph_mdsmap_get_addr()`, and `ceph_mdsmap_is_laggy()`.
- Mount-time request gating uses `ceph_mdsmap_is_cluster_available()` when `MOUNTWAIT` is disabled.
- Metric sending checks MDS state via the map before emitting metrics.

## Risks

- Decode cursor safety is critical. Many skipped fields are version-gated, and a single wrong size can corrupt all later fields or falsely accept a bad map.
- `CEPH_MDS_IS_READY` relies on C operator precedence in a compact ternary expression. Its behavior is state-positive plus either laggy ignored or non-laggy required; changes should make this explicit to avoid subtle routing bugs.
- `possible_max_rank` can be resized after the `in` set. Any users must tolerate ranks without populated active info.
- Namespace validation rejects maps with an fs name that does not match the mount option. Incorrect string length handling can fail mounts against multi-filesystem clusters.
- The decoder ignores invalid rank entries instead of failing the whole map. This is intentional but can leave sparse `m_info` arrays that callers must handle through state checks.
- Availability is conservative but coarse: it only checks active rank count and laggy/damaged/enabled flags, not per-rank address usability.

## Test/Build Signals

- Build coverage should compile with current Ceph wire structs and MDS state constants.
- Decode tests or runtime mount tests should cover old map versions, version 8 fs names, damaged maps, laggy ranks, export targets, address-vector decoding under msgr2, max xattr size version 18, and maps with sparse or temporarily high rank ids.
- Request routing should be observed to avoid laggy ranks when non-laggy ranks exist and to fall back to laggy ranks only when needed.
- Mount behavior should report `-EHOSTUNREACH` or wait according to `MOUNTWAIT` when `ceph_mdsmap_is_cluster_available()` returns false.
