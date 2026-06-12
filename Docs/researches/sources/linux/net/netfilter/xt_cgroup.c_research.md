# Research: sources/linux/net/netfilter/xt_cgroup.c

## Purpose
`xt_cgroup.c` implements the `cgroup` match, matching packets by the originating socket's cgroup path or net_cls classid.

## Important APIs/Data Structures
Revision 0 uses `struct xt_cgroup_info_v0` for classid matching. Revisions 1 and 2 use path/classid structures with hidden `struct cgroup *priv`. Runtime reads `skb->sk`, `sk_cgrp_data`, `sock_cgroup_ptr()`, and optional `sock_cgroup_classid()`.

## Control Flow
Checkentry validates inversion bits, requires exactly one of path or classid for revisions 1/2, checks `CONFIG_CGROUP_NET_CLASSID` for classid modes, and resolves path strings with `cgroup_get_from_path()`. Runtime requires a full socket in the same net namespace, then checks descendant relationship for path mode or classid equality for classid mode. Destroy releases path cgroup references.

## Dependencies
The file depends on x_tables, socket cgroup data, cgroup core APIs, and optional `CONFIG_CGROUP_NET_CLASSID`.

## Integration Points
It registers `cgroup` revisions 0, 1, and 2 for `NFPROTO_UNSPEC`, limited to local-out, postrouting, and local-in hooks.

## Risks
Packets without a socket, with non-full sockets, or from another namespace never match. Classid modes are unavailable without net_cls cgroups. Path references must be released in destroy.

## Test/Build Signals
Build with and without `CONFIG_CGROUP_NET_CLASSID`. Test path and classid modes, invalid combined/empty configuration, path length and invalid path errors, namespace mismatch, socketless packets, inversion, and cgroup reference release.
