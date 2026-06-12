# Research: sources/linux/fs/nfs/dns_resolve.h

## Purpose
`dns_resolve.h` declares the NFS DNS resolver interface and hides build-time differences between kernel-DNS and userspace-upcall resolver modes. It provides the hostname length limit and lifecycle prototypes used by NFS client setup code.

## Important APIs and Data Structures
The header defines `NFS_DNS_HOSTNAME_MAXLEN` as 128 and declares `nfs_dns_resolve_name()`, which resolves a hostname in a network namespace into a `sockaddr_storage`. It conditionally exposes resolver lifecycle functions.

When `CONFIG_NFS_USE_KERNEL_DNS` is enabled, `nfs_dns_resolver_init()`, `nfs_dns_resolver_destroy()`, `nfs_dns_resolver_cache_init()`, and `nfs_dns_resolver_cache_destroy()` are inline no-ops because `dns_resolve.c` uses the generic kernel DNS resolver directly. Otherwise, the functions are external and implemented by the SUNRPC cache/upcall path in `dns_resolve.c`.

## Control Flow
Include-time control flow is entirely preprocessor-driven. Callers can invoke resolver initialization and per-network cache setup unconditionally; the header makes those calls no-ops for the kernel DNS configuration. The actual name resolution call is always external because both build modes provide a real `nfs_dns_resolve_name()` implementation.

## Dependencies
The declarations reference `struct net` and `struct sockaddr_storage`, supplied by surrounding kernel networking headers in translation units that include this header. The header is paired directly with `dns_resolve.c` and with NFS network namespace initialization code that calls the lifecycle functions.

## Integration Points
This file is the compile-time contract between NFS client initialization and the resolver implementation. It lets NFS code avoid sprinkling `CONFIG_NFS_USE_KERNEL_DNS` checks around resolver setup and teardown. `dns_resolve.c` includes it to share the hostname maximum and exported resolver prototype.

## Risks
The no-op lifecycle functions mean kernel-DNS builds will not create the NFS-specific rpc_pipefs cache; any caller expecting cache side effects would be wrong. The maximum hostname length is fixed here and must stay consistent with parser buffers in the upcall implementation. Because the header does not include networking type definitions itself, include-order assumptions matter.

## Test and Build Signals
The main signal is successful compilation in both resolver configurations. Tests should include NFS client module initialization and network namespace setup/teardown in both modes, plus direct callers of `nfs_dns_resolve_name()` to ensure the always-external function remains linked.
