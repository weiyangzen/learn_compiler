# Research: sources/linux/fs/smb/client/cifs_spnego.c

## Purpose
This file implements CIFS SPNEGO key upcall support. It registers the `cifs.spnego` key type, builds request-key descriptions for Kerberos-style session setup, caches upcall results in a dedicated thread keyring, and returns keys carrying session keys and security blobs.

## Important APIs/Data Structures
- `cifs_spnego_key_type` defines instantiate, destroy, and describe handlers for `cifs.spnego`.
- `cifs_get_spnego_key` builds a description string and calls `request_key`.
- `init_cifs_spnego` creates override credentials and a `.cifs_spnego` keyring, then registers the key type.
- `exit_cifs_spnego` revokes the keyring, unregisters the key type, and drops credentials.
- The payload layout is described by `struct cifs_spnego_msg` in `cifs_spnego.h`.

## Control Flow
Key instantiation duplicates the prepared payload into `key->payload.data[0]`; destruction frees it. Initialization prepares kernel credentials, allocates a root-owned keyring, registers the key type, marks the keyring clearable by root, installs it as the thread keyring for the override credentials, and stores `spnego_cred`.

`cifs_get_spnego_key` calculates enough space for a semicolon-delimited key description, then emits version, host, IPv4/IPv6 address, selected security mechanism, Linux uid, credential uid, optional username, pid, and upcall target. It runs `request_key` under `spnego_cred`, traces the result, and optionally dumps the returned blob in debug builds.

## Dependencies
The file depends on kernel keyrings, request-key infrastructure, credentials, inet address formatting, CIFS session/server structures, debug and trace helpers, and auth mechanism flags set by SPNEGO negotiation parsing.

## Integration Points
Session setup code calls `cifs_get_spnego_key` when Kerberos/SPNEGO authentication is needed. Userspace helpers satisfy the request-key upcall using the description string and return a `cifs_spnego_msg`. `asn1.c` influences the `sec=` field by setting server security flags.

## Risks
The key description is an ABI with userspace helpers; changing field names or formatting can break authentication. Description length accounting must cover every emitted field. Usernames and hostnames are embedded directly in the description. The dedicated credential/keyring lifecycle must remain ordered: revoke, unregister, then put credentials. Debug dumping of returned blobs can expose sensitive material.

## Test/Build Signals
Build requires `CONFIG_CIFS_UPCALL`. Runtime signals include key type registration, request-key helper invocation for IPv4 and IPv6 servers, Kerberos/MS Kerberos/IAKerb selection, mount versus app upcall target, key caching, failure propagation, and cleanup during module unload.
