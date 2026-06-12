# Research: sources/linux/fs/smb/client/cifs_spnego.h

## Purpose
This header declares the CIFS SPNEGO upcall ABI and key retrieval entry point used by the SMB client for Kerberos/SPNEGO session setup.

## Important APIs/Data Structures
- `CIFS_SPNEGO_UPCALL_VERSION` is the request-key description version.
- `struct cifs_spnego_msg` describes the userspace-provided payload: version, flags, session-key length, security-blob length, and concatenated data.
- `cifs_spnego_key_type` is the registered kernel key type.
- `cifs_get_spnego_key` requests a SPNEGO key for a CIFS session and server.

## Control Flow
This header has no executable flow. The implementation registers the key type, issues request-key upcalls, and interprets payloads according to `struct cifs_spnego_msg`.

## Dependencies
The declarations depend on kernel key types and CIFS session/server forward declarations provided by including contexts.

## Integration Points
`cifs_spnego.c` implements the declarations. Session setup code uses `cifs_get_spnego_key`, and userspace request-key helpers must fill payloads compatible with `struct cifs_spnego_msg`.

## Risks
The struct is part of the kernel-to-userspace helper contract. Version mismatches, wrong length fields, or unexpected flags can break authentication. The flexible data array requires consumers to validate that session key and security blob lengths fit the actual key payload.

## Test/Build Signals
Build signals include successful compilation when `CONFIG_CIFS_UPCALL` includes `cifs_spnego.o`. Runtime signals include userspace helper compatibility with version 2 and correct parsing of session key plus security blob lengths.
