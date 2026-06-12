# Research: sources/linux/fs/afs/cmservice.c

## Purpose
Implements the AFS/YFS cache-manager callback RxRPC service dispatch and request unmarshalling for callback breaks, callback-state initialization, probes, UUID probes, and capability queries.

## Important APIs/data structures
- `afs_cm_incoming_call()` maps incoming operation IDs to `struct afs_call_type` handlers.
- Call types include `afs_SRXCBCallBack`, `afs_SRXCBInitCallBackState`, `afs_SRXCBInitCallBackState3`, `afs_SRXCBProbe`, `afs_SRXCBProbeUuid`, `afs_SRXCBTellMeAboutYourself`, and `afs_SRXYFSCB_CallBack`.
- Worker handlers `SRXAFSCB_*` perform callback break/reset/probe replies.
- Deliver functions incrementally extract XDR request data into `call->buffer`, `call->tmp`, and `call->request`.

## Control flow
Incoming calls switch on `call->operation_ID`, set the service-specific call type and name, initialize extraction, and return whether the call is accepted. CB.CallBack delivery extracts a count, validates against `AFSCBMAX`, unmarshals FID array entries, validates/discards callback records, and worker execution calls `afs_break_callbacks()` then sends an empty reply. Init/probe operations discard or validate request bodies and reply empty; UUID variants unmarshal UUIDs and compare to server or net UUID. TellMeAboutYourself builds an interface/capability reply containing the cache-manager UUID and error-translation capability. YFS callback delivery unmarshals wider YFS FIDs.

## Dependencies
Depends on RxRPC/AFS call infrastructure from `internal.h`, `afs_cm.h` operation IDs, `protocol_yfs.h` YFS FID layout, callback invalidation in `callback.c`, server/net UUIDs, XDR/endian helpers, and tracing.

## Integration points
This is the server-side callback endpoint for fileservers. It feeds callback breaks into `callback.c`, callback-state resets into server/volume callback state, and probe/capability replies into fileserver liveness/security behavior.

## Risks
Incremental unmarshalling must handle `-EAGAIN`, allocation failure, count mismatch, and protocol errors without double-freeing call buffers. UUID mismatch handling for InitCallBackState3 logs but still returns success. Unsupported opcodes must be rejected consistently. Batch callback counts are capped but still allocate proportional memory.

## Test/build signals
Tests should issue each supported callback opcode, fragmented receive paths requiring multiple deliver calls, oversized callback counts, count mismatches, UUID match/mismatch, YFS FID decoding, unsupported opcode rejection, and reply state validation failures.
