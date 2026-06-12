# Research: sources/linux/fs/nfs/nfs4namespace.c

## Purpose

This file implements NFSv4 namespace traversal support: converting NFSv4 pathname components to POSIX paths, parsing server names, negotiating security for `WRONGSEC`, following referrals, performing submounts, and replacing transports during migration based on `fs_locations`.

## Important APIs and Data Structures

- `nfs_parse_server_name()` resolves server strings via numeric parsing, universal addresses, or DNS resolution and optionally sets a port.
- `nfs4_negotiate_security()` handles `SECINFO` lookup and returns an RPC client cloned with the best locally supported auth flavor.
- `nfs4_submount()` handles crossing into referrals or ordinary submounts.
- `nfs4_replace_transport()` tries migration locations and updates a server transport/client binding.
- Internal helpers operate on `struct nfs4_pathname`, `struct nfs4_fs_locations`, `struct nfs4_fs_location`, `struct nfs_fs_context`, and `struct rpc_clnt`.

## Control Flow

Path conversion starts with `nfs4_pathname_len()` validating component and total lengths, followed by `nfs4_pathname_string()` allocating a leading-slash POSIX path. `nfs4_path()` extracts the path portion from an NFS source string, including IPv6 bracket handling. Referral validation checks that the server-provided `fs_root` is a prefix of the current dentry path.

Security negotiation allocates a page for `SECINFO` results, calls `nfs4_proc_secinfo()`, and scans returned flavors in server order. For supported flavors matching mount `sec=` constraints, it clones the RPC client and verifies a credential can be created.

Referral handling obtains `fs_locations` for the referral dentry, validates the path, then iterates locations. `try_location()` resolves each server name, updates the fs context hostname/export/source fields, sets the NFS port, and calls `nfs4_get_referral_tree()` until one location mounts successfully.

`nfs4_submount()` redoes mountpoint lookup to refresh attributes and security flavor, then chooses referral handling if the attributes include `NFS_ATTR_FATTR_V4_REFERRAL`; otherwise it calls the generic NFS submount path. Migration replacement similarly iterates `fs_locations`, resolves usable server addresses, and calls `nfs4_update_server()`.

## Dependencies

The file depends on VFS dentries/mount contexts, SunRPC client cloning and address parsing, NFS DNS resolution, NFSv4 procedures for `SECINFO`, `LOOKUP`, and `FS_LOCATIONS`, and server update/referral creation functions declared in `nfs4_fs.h`. It also uses generic NFS mount context and path helpers from `internal.h`/`nfs.h`.

## Integration Points

- `nfs4_fs.h` declares `nfs4_negotiate_security()`, `nfs4_submount()`, `nfs4_replace_transport()`, and `nfs_parse_server_name()`.
- `nfs4client.c` provides `nfs4_create_referral_server()` and `nfs4_update_server()`, which are called through referral/migration setup paths.
- The NFSv4 procedure layer provides `nfs4_proc_secinfo()`, `nfs4_proc_lookup_mountpoint()`, and `nfs4_proc_fs_locations()`.
- VFS automount/submount code reaches this file when crossing NFSv4 mountpoints or referrals.

## Risks

Referral and migration paths involve remote-provided names and paths, so length validation, IPv6 parsing, DNS failure handling, and source string reconstruction must remain strict. Security negotiation must respect mount `sec=` restrictions and avoid returning an RPC client whose credentials cannot be used. The fs context is mutated while trying locations; allocation failures or partial attempts must not leave invalid pointers. Transport replacement affects live server connectivity and must handle all returned locations without leaking hostname/address allocations.

## Test/Build Signals

Runtime validation requires NFSv4 referrals, replicated locations, `WRONGSEC`/`SECINFO` responses, IPv4/IPv6 server names, DNS-resolved server names, and server migration. Signals include successful referral submounts, correct fallback across multiple locations, security flavor selection constrained by mount options, and successful `nfs4_replace_transport()` during migration recovery.
