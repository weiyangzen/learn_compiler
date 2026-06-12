# Research: sources/linux/fs/afs/protocol_afs.h

## Purpose
`protocol_afs.h` defines small AFS3 protocol capability constants shared by client code. It captures the maximum capability vector length and the bit assignments in fileserver capability word 0.

## Important APIs/Data Structures
- `AFSCAPABILITIESMAX` sets the maximum number of words in a capability set.
- `AFS3_VICED_CAPABILITY_ERRORTRANS` indicates UAE error translation support.
- `AFS3_VICED_CAPABILITY_64BITFILES` indicates 64-bit FetchData/StoreData support.
- `AFS3_VICED_CAPABILITY_WRITELOCKACL` and `AFS3_VICED_CAPABILITY_SANEACLS` describe ACL/lock capability flags.

## Control Flow
This header has no control flow. It is a protocol constant definition file consumed by fileserver client/probe code.

## Dependencies
The header is self-contained and uses only preprocessor definitions.

## Integration Points
Fileserver capability probing and RPC selection use these constants to decide whether to translate errors, use 64-bit data operations, or adjust ACL/locking behavior. `internal.h` declares server flags that likely mirror these protocol outcomes, such as `AFS_SERVER_FL_HAS_FS64`.

## Risks
Incorrect bit values would mis-detect server features and could select incompatible RPCs. Because these are wire-protocol constants, changes must match AFS3 protocol definitions exactly.

## Test/Build Signals
Build signal is inclusion by AFS client code without type dependencies. Runtime validation comes from probing fileservers with different capability sets and observing selected RPC variants and server flags.
