# Research: sources/linux/security/selinux/ss/services.c

## Purpose

`services.c` is the SELinux security server implementation. It owns policy installation, access-vector computation, SID/context conversion, object SID lookup, boolean mutation, audit rule matching, NetLabel conversion, policy readback, and notifications after policy changes.

## Important APIs/Data Structures

- Policy lifecycle: `security_load_policy()`, `selinux_policy_commit()`, `selinux_policy_cancel()`, `security_read_policy()`, and `security_read_state_kernel()`.
- Access decisions: `security_compute_av()`, `security_compute_xperms_decision()`, `services_compute_xperms_decision()`, `security_bounded_transition()`, and helper decision mapping from policy permissions to kernel permission bits.
- SID/context conversion: `security_sid_to_context*()`, `security_context_to_sid*()`, `services_convert_context()`, `security_sid_mls_copy()`, and `security_get_initial_sid_context()`.
- Object labeling queries: `security_port_sid()`, `security_ib_pkey_sid()`, `security_ib_endport_sid()`, `security_netif_sid()`, `security_node_sid()`, `security_genfs_sid()`, and `security_fs_use()`.
- Policy metadata: `security_get_bools()`, `security_set_bools()`, `security_get_bool_value()`, `security_get_classes()`, `security_get_permissions()`, unknown-class queries, and policy capability checks.

## Control Flow

On policy load, `security_load_policy()` allocates a new `selinux_policy`, reads `policydb`, builds kernel class mappings, loads initial SIDs, preserves booleans for reloads, and converts the old SID table into the new policy. `selinux_policy_commit()` freezes the old sidtab, RCU-publishes the new policy, loads policy capabilities, marks first initialization if needed, waits for readers, frees the old policy, and notifies AVC, netlink, status page, NetLabel, XFRM, and IMA.

Access checks acquire the active policy under RCU, translate kernel class/permission numbers to policy values, find SID contexts in the sidtab, walk type attribute maps, query avtabs and conditionals, enforce constraints/MLS, then map policy decisions back to kernel permission bits. Context conversion parses `user:role:type[:mls]`, validates against policy role/user/type/MLS rules, and inserts or finds SIDs in the sidtab, retrying on `-ESTALE` during policy replacement.

Object SID functions scan the relevant `policydb` object-context list and lazily convert matching contexts to SIDs with release/acquire ordering. Boolean changes duplicate only conditional policy state, update values, re-evaluate conditional rules, publish the shallow-copy policy through RCU, and notify consumers.

## Dependencies

The file depends on nearly every SELinux security-server component: `policydb`, `sidtab`, `context`, `conditional`, `mls`, `avtab`, AVC interfaces, object security blobs, NetLabel, XFRM, audit, IMA, policy capability names, and class maps. Kernel dependencies include RCU, spinlocks, audit, vmalloc, network label APIs, parser/wildcard helpers, and superblock/socket structures.

## Integration Points

LSM hooks call these APIs to decide permissions, label filesystems, resolve network peers, process audit rules, and convert between secids and strings. `selinuxfs` uses policy readback, booleans, class/permission enumeration, status updates, and sidtab hash stats. `xfrm.c`, `netlabel.c`, AVC, netlink, and IMA are notified during policy changes.

## Risks

RCU publication and sidtab freezing are concurrency-critical; stale policy pointers or missed `-ESTALE` retries can map contexts into the wrong policy. Unknown class/permission handling must match `allow_unknown` and `reject_unknown`. Access-vector mapping can silently grant or deny wrong bits if class maps drift. Boolean updates shallow-copy most policy state, so freeing only duplicated conditional parts is essential. Object SID lazy caching uses SMP barriers and must not publish a SID before its sidtab entry is visible.

## Test/Build Signals

Build signals include SELinux with/without MLS, NetLabel, XFRM, audit, IMA, Infiniband, conditionals, and policy capability support. Runtime signals include successful initial load and reload, AVC cache reset sequence increments, preserved booleans across reloads, correct `sid_to_context`/`context_to_sid` round trips, expected labels for ports/nodes/genfs/fs_use, valid NetLabel/XFRM peer resolution, and audit rules returning `-ESTALE` after policy sequence changes.
