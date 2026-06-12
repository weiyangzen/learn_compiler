# Research: sources/linux/fs/afs/protocol_uae.h

## Purpose
`protocol_uae.h` defines the Universal AFS Error code namespace. These constants represent protocol-level errno-like abort values that AFS/YFS servers can return.

## Important APIs/Data Structures
- The anonymous enum maps `UAE*` names to the `0x2f6df00` error table range.
- Constants cover POSIX-like errors, network errors, filesystem errors, quota/media errors, and remote I/O conditions.

## Control Flow
This header has no executable control flow. It is a constant table for interpreting remote abort codes.

## Dependencies
The header is self-contained.

## Integration Points
`misc.c` includes this header and maps selected UAE constants to Linux errnos in `afs_abort_to_error()`. `rotate.c` checks UAE aborts such as `UAEIO`, `UAENOSPC`, and `UAEDQUOT` when deciding whether to fail over or return final errors.

## Risks
The table must remain numerically stable because the values are wire-visible abort codes. Missing mappings in `misc.c` default to `-EREMOTEIO`, so adding protocol constants here without translation may degrade error specificity.

## Test/Build Signals
Compile coverage is trivial inclusion. Runtime signals appear when servers return UAE aborts: user-visible errno should match expected Linux errors, and retry logic should handle volume/disk/quota cases correctly.
