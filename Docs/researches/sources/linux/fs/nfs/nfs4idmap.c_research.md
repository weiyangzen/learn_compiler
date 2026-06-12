# Research: sources/linux/fs/nfs/nfs4idmap.c

## Purpose

This file implements NFSv4 owner/group idmapping for the client. It maps NFSv4 owner and group strings to kernel `kuid_t`/`kgid_t`, maps local IDs back to NFSv4 strings, manages keyring-based id resolution, and provides a legacy rpc_pipefs upcall path for userspace idmapping helpers.

## Important APIs and Data Structures

- `struct idmap` stores per-client idmapping state: rpc_pipefs directory object, pipe data, pending legacy upcall, mutex, and user namespace.
- `struct idmap_legacy_upcalldata` carries one rpc_pipefs upcall message and the request-key authorization key.
- Key types `id_resolver` and `id_legacy` back modern and legacy resolution.
- Public lifecycle APIs are `nfs_idmap_init()`, `nfs_idmap_quit()`, `nfs_idmap_new()`, and `nfs_idmap_delete()`.
- Attribute helpers `nfs_fattr_init_names()`, `nfs_fattr_free_names()`, and `nfs_fattr_map_and_free_names()` manage owner/group names decoded into `struct nfs_fattr`.
- Mapping APIs are `nfs_map_name_to_uid()`, `nfs_map_group_to_gid()`, `nfs_map_uid_to_name()`, `nfs_map_gid_to_group()`, and `nfs_map_string_to_numeric()`.

## Control Flow

Global initialization creates a kernel credential with a `.id_resolver` thread keyring, registers both key types, and stores the credential in `id_resolver_cache`. Per-client initialization allocates an `idmap`, captures the RPC client's user namespace, creates rpc_pipefs pipe data, and registers an `idmap` pipe directory object under the client's pipe directory.

Name-to-ID mapping first attempts `nfs_map_string_to_numeric()` if the server supplied a numeric string without a domain. Otherwise it builds a key description such as `uid:name`, requests an `id_resolver` key, and falls back to the legacy key type with auxiliary `idmap` data. Returned key payloads are parsed as numeric strings and converted with `make_kuid()` or `make_kgid()` in the idmap's user namespace.

ID-to-name mapping converts a local ID to a namespace-relative integer, tries a key lookup unless `NFS_CAP_UIDGID_NOMAP` says numeric mapping is acceptable, and falls back to emitting a decimal string.

Legacy upcalls parse the target key description into an `idmap_msg`, queue it on the rpc_pipefs pipe, then wait for userspace to downcall a matching message. The downcall verifies type, conversion, name/ID identity, and success status before instantiating the key and setting its timeout.

## Dependencies

The file depends on Linux keyrings, request-key authorization, user namespaces, rpc_pipefs, parser helpers, NFS network namespace state, NFS idmap UAPI structures, NFS tracepoints, and `struct nfs_client`/`struct nfs_server` from the NFS client. It is called by client lifecycle code in `nfs4client.c` and by attribute decoding/update paths elsewhere in the NFS client.

## Integration Points

- `nfs4client.c` calls `nfs_idmap_new()` during client allocation and `nfs_idmap_delete()` during shutdown.
- NFSv4 XDR/attribute handling calls `nfs_fattr_map_and_free_names()` after owner/group strings are decoded.
- Mapping APIs are declared in `nfs4idmap.h` and used by the wider NFSv4 attribute and ACL code.
- Tracepoints `trace_nfs4_map_*` expose mapping results for diagnostics.

## Risks

Idmapping failures can change file ownership presentation or cause permission problems. User namespace conversion must reject invalid IDs with `-ERANGE`. Legacy upcalls allow only one pending upcall per `idmap`; races are controlled with a mutex and `xchg()`/`cmpxchg()`, so lifetime and completion ordering are critical. Key payload validation must prevent mismatched userspace replies from instantiating the wrong key. Numeric-string fallback must not treat names with domains as numeric IDs.

## Test/Build Signals

Build coverage requires keyring and rpc_pipefs support used by the NFS client. Runtime signals include key type registration messages, rpc_pipefs `idmap` pipe creation, successful owner/group display on NFSv4 mounts, user namespace idmapping behavior, tracepoints for all four map directions, cache timeout behavior through `nfs_idmap_cache_timeout`, and fallback to numeric strings when idmapping is disabled or unavailable.
