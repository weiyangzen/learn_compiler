# Research: sources/linux/fs/smb/client/dns_resolve.c

## Purpose
`dns_resolve.c` provides hostname-to-IP resolution for CIFS DFS and reconnect paths. It converts literal IP addresses without upcalls, optionally expands NetBIOS-style names with a DNS domain, calls the kernel DNS resolver, and converts resolver strings into socket addresses.

## Important APIs and Data Structures
- Public API: `dns_resolve_name(const char *dom, const char *name, size_t namelen, struct sockaddr *ip_addr)`.
- Internal helper: `resolve_name()` wraps `dns_query()` and `cifs_convert_address()`.
- Inputs and outputs are plain hostname slices and `struct sockaddr` storage supplied by callers.

## Control Flow
`dns_resolve_name()` validates arguments, then first attempts to interpret `name` as an IPv4 or IPv6 address through `cifs_convert_address()`. If conversion succeeds, it returns without any DNS upcall.

If a DNS domain is available and the name looks like a NetBIOS name (`cifs_netbios_name()`), it builds `name.domain` and tries that fully qualified name first. On success it returns immediately. If that resolution fails, or if no domain/FQDN attempt applies, it resolves the original name.

`resolve_name()` calls `dns_query()` in the current task's network namespace. On success, it logs the result, converts the returned IP string into the caller's sockaddr, frees the resolver string, and maps conversion failure to `-EHOSTUNREACH`.

## Dependencies
The file depends on Linux inet, slab, and DNS resolver APIs plus CIFS helpers from `dns_resolve.h`, `cifsglob.h`, `cifsproto.h`, and `cifs_debug.h`. It relies on `current->nsproxy->net_ns`, `dns_query()`, `cifs_convert_address()`, and `cifs_netbios_name()`.

## Integration Points
`dfs_parse_target_referral()` uses `dns_resolve_unc()` from the header, which reaches this file, to resolve DFS target UNCs during mount. `connect.c` uses `dns_resolve_name()` to refresh a server's destination address during reconnect. `dfs_cache.c` uses `dns_resolve_unc()` to compare a target share hostname with the connected server address during forced DFS refresh.

## Risks
Resolution occurs in the current network namespace, so callers must be aware of namespace context. Domain expansion allocates `namelen + domain length + 2` bytes and depends on `CIFS_MAX_DOMAINNAME_LEN` truncation behavior. DNS upcall failure falls back from FQDN to original name, which is useful but can mask domain configuration problems. Literal address handling depends on `cifs_convert_address()` returning a positive value for success.

## Test and Build Signals
Build coverage needs kernel DNS resolver support and CIFS DFS users. Runtime tests should cover literal IPv4 and IPv6 addresses, hostnames with and without a DNS domain, NetBIOS names expanded to FQDN, resolver failure returning a negative errno, and reconnect paths where a hostname's address changes.
