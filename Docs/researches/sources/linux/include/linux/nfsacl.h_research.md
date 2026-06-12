# Research: sources/linux/include/linux/nfsacl.h

## Purpose
Declares NFS ACL protocol constants and helpers for encoding/decoding POSIX ACLs over the NFS ACL side protocol.

## Important APIs/Data Structures
The header includes UAPI NFS ACL constants and declares ACL XDR sizing/encode/decode helpers such as `nfsacl_size()`, `nfsacl_encode()`, and `nfsacl_decode()` when POSIX ACL support is enabled; disabled builds provide stubs or omit functionality depending on configuration.

## Control Flow
NFS ACL get/set paths compute XDR sizes, encode POSIX ACL entries into protocol buffers, decode replies into POSIX ACL structures, and map errors through NFS common status handling.

## Dependencies
Depends on UAPI NFS ACL definitions and POSIX ACL/XDR types supplied by including code/configuration.

## Integration Points
Used by NFSv3 ACL client/server support and by XDR code that carries ACL payloads.

## Risks
ACL entry counts and XDR buffer lengths must be validated to avoid truncation or overrun. Config-dependent stubs must preserve compile behavior when ACL support is off.

## Test/Build Signals
Build with and without POSIX ACL/NFS ACL support. Tests should get/set/default ACLs, handle large ACLs near limits, and verify disabled-config behavior.
