# Research: sources/linux/fs/nfsd/netlink.h

## Purpose
`netlink.h` is the generated internal header for NFSD's generic-netlink family.

## Important APIs/Data Structures
- Declares common nested attribute policies `nfsd_sock_nl_policy` and `nfsd_version_nl_policy`.
- Declares NFSD netlink command handlers for RPC status dump, thread get/set, version get/set, listener get/set, and pool-mode get/set.
- Declares `extern struct genl_family nfsd_nl_family`.

## Control Flow
The header has no runtime control flow. It provides declarations used by generated netlink registration code and concrete NFSD handler implementations.

## Dependencies
- Generic netlink kernel headers.
- UAPI NFSD netlink definitions.

## Integration Points
- Included by `netlink.c` and by NFSD code that implements the declared command callbacks.
- Serves as the bridge between generated YNL glue and hand-written server management logic.

## Risks
- It is generated from `Documentation/netlink/specs/nfsd.yaml`; manual edits can be overwritten.
- Handler prototypes must remain synchronized with generic-netlink expectations.
- Policy array sizes depend on UAPI enum terminal values.

## Test/Build Signals
- Compile/link failures catch missing handlers or family declaration mismatches.
- YNL regeneration and generic-netlink command tests validate the generated contract.
