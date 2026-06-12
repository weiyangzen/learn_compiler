# Research: sources/linux/fs/afs/afs_cm.h

## Purpose
Defines AFS cache-manager callback service constants, operation numbers, and capability bits.

## Important APIs/data structures
- `AFS_CM_PORT` is the callback/cache-manager port.
- `CM_SERVICE` identifies the RxRPC service.
- `enum AFS_CM_Operations` lists callback RPC operation IDs such as `CBCallBack`, `CBInitCallBackState`, `CBProbe`, `CBGetLock`, `CBProbeUuid`, and `CBTellMeAboutYourself`.
- `AFS_CAP_ERROR_TRANSLATION` advertises error-translation capability.

## Control flow
No executable flow. Operation constants are consumed by callback service dispatch.

## Dependencies
The constants are protocol-level and depend on RxRPC service dispatch in the AFS client.

## Integration points
`cmservice.c` switches on these operation IDs to choose a call type. `cm_security.c` uses the capability bit in YFS/RxGK appdata and callback capability replies.

## Risks
Incorrect operation numbers break wire compatibility with fileservers. The port comment says "file server port" despite being the cache-manager port, which can confuse maintainers.

## Test/build signals
Callback RPC tests should verify each supported opcode dispatches to the intended handler and unsupported opcodes are rejected with the expected abort.
