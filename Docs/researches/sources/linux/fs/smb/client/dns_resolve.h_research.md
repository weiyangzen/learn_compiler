# Research: sources/linux/fs/smb/client/dns_resolve.h

## Purpose
`dns_resolve.h` declares CIFS DNS resolution helpers and provides a small UNC-specific inline wrapper. It is the public interface used by DFS and reconnect code when a hostname must be extracted from a UNC path and converted into a socket address.

## Important APIs and Data Structures
- `dns_resolve_name()` resolves a hostname slice, optionally using a DNS domain, into `struct sockaddr`.
- `dns_resolve_unc()` validates a UNC string, extracts the hostname via `extract_unc_hostname()`, and calls `dns_resolve_name()`.
- The header uses `struct sockaddr` from Linux networking APIs and CIFS helper declarations from `cifsglob.h` and `cifsproto.h`.

## Control Flow
Callers with a UNC path pass it to `dns_resolve_unc()`. The inline rejects NULL or too-short strings, extracts the server component and length, rejects empty hostnames, and delegates to `dns_resolve_name()`. Callers that already have a hostname slice can call `dns_resolve_name()` directly.

## Dependencies
This header depends on Linux networking definitions and CIFS protocol helpers. The actual resolver implementation lives in `dns_resolve.c`; UNC parsing is supplied by `extract_unc_hostname()` from CIFS core code outside this listed subset.

## Integration Points
`dfs.c` uses `dns_resolve_unc()` after parsing a DFS referral target into a UNC. `dfs_cache.c` uses it when comparing target shares against a connected server. `connect.c` includes this header to refresh reconnect destination addresses through `dns_resolve_name()`.

## Risks
`dns_resolve_unc()` only performs basic length and hostname checks; it assumes `extract_unc_hostname()` understands all UNC separator variants. Callers must pass writable sockaddr storage of the correct size. Since this is an inline wrapper, changes here can affect several DFS/reconnect paths at compile time.

## Test and Build Signals
Build signals are straightforward include compatibility with DFS and connect files. Runtime signals include resolving `\\server\share`, `//server/share`, literal-address UNCs, malformed UNC strings returning `-EINVAL`, and DFS referral targets with domain-qualified or NetBIOS hostnames.
