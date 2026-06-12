# Research: sources/linux/include/linux/sunrpc/xdrgen/nfs4_1.h

## Purpose
Provides generated XDR type definitions and encoded-size macros for selected NFSv4.1 attributes and open/delegation/ACL structures.

## Important APIs/data structures
Important definitions include generated integer aliases, `bitmap4`, UTF-8 string aliases, `struct nfstime4`, `open_arguments4`, share access/deny/want enums, open claim/create mode enums, delegation type enum, ACL model/scope/tag enums, `struct posixace4`, and `NFS4_*_sz` encoded-size macros.

## Control flow
The header is declarative. NFSv4.1 encode/decode code uses these generated structs and macros to marshal attributes such as offline state, delegation timestamps, open arguments, ACL trueform, and POSIX ACL entries.

## Dependencies
Depends on generated `_defs.h` built-in typedefs and XDR size unit constants.

## Integration points
Consumed by NFSv4.1 client/server XDR code that supports generated protocol structures and attribute encoding.

## Risks
Generated enum values and attribute IDs are wire ABI. Encoded-size macros must stay synchronized with the structs and any generator changes.

## Test/build signals
NFSv4.1 build coverage, attribute encode/decode tests, OPEN/delegation interop, POSIX ACL attribute tests, and size macro validation are useful signals.
