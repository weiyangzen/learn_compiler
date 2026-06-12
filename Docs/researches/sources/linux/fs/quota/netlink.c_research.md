# Research: sources/linux/fs/quota/netlink.c

## Purpose
`netlink.c` exposes quota warnings to userspace through a generic netlink family named `VFS_DQUOT`. It lets the generic dquot engine and other filesystem quota implementations notify listeners when hard limits, soft limits, or below-limit transitions occur.

## Important APIs/data structures
The main exported API is `quota_send_warning(struct kqid qid, dev_t dev, const char warntype)`. The file defines one multicast group, `"events"`, and a `genl_family` with command `QUOTA_NL_C_WARNING` and attributes such as quota type, excess id, warning type, device major/minor, and causing uid.

## Control flow
At `fs_initcall`, `quota_init` registers the generic netlink family. When `quota_send_warning` is called, it allocates a netlink skb with `GFP_NOFS`, creates the generic netlink header with a monotonically increasing sequence, appends typed attributes, finalizes the message, and multicasts it to the events group. Attribute construction or allocation failure logs an error and frees the skb.

## Dependencies
The file depends on generic netlink APIs, quota constants from `quotaops.h`, current credentials, namespace conversion helpers from `kqid.c`, and device number macros. `GFP_NOFS` is important because calls can originate from filesystem write paths where reclaim recursion could deadlock.

## Integration points
`dquot.c` calls `quota_send_warning` from `flush_warnings` after limit checks. Filesystems that do not use generic dquots can still call the exported function directly to produce consistent userspace quota events.

## Risks
Message allocation can fail under memory pressure, so userspace warning delivery is best effort. The ids are converted in the initial user namespace using munged conversion, which is suitable for global notification but loses exact namespace context for unmapped ids. Attribute-size changes must stay synchronized with `msg_size`, `QUOTA_NL_A_*` definitions, and userspace listeners.

## Test/build signals
Build coverage requires generic netlink and quota warning constants. Runtime signals include successful registration of the `VFS_DQUOT` family, userspace listeners receiving events while quota writes exceed limits, and no filesystem reclaim deadlocks during warning generation.
