# Research: sources/linux/drivers/tee/optee/optee_ffa.h

## Purpose
`optee_ffa.h` defines the FF-A service ABI constants used between the Linux OP-TEE driver and OP-TEE secure partition. It documents register-level request/response formats for blocking calls, yielding calls, async notification, shared-memory unregister, and protected-memory release.

## Important APIs/Data Structures
The file defines OP-TEE FF-A version constants, call ID constructors `OPTEE_FFA_BLOCKING_CALL()` and `OPTEE_FFA_YIELDING_CALL()`, service IDs such as `OPTEE_FFA_GET_API_VERSION`, `OPTEE_FFA_EXCHANGE_CAPABILITIES`, `OPTEE_FFA_UNREGISTER_SHM`, `OPTEE_FFA_ENABLE_ASYNC_NOTIF`, `OPTEE_FFA_RELEASE_PROTMEM`, and yielding return codes including `OPTEE_FFA_YIELDING_CALL_RETURN_RPC_CMD`.

## Control Flow
There is no C control flow. The constants drive FF-A direct-message calls in `ffa_abi.c`: probe performs blocking version/capability calls, normal TEE operations use yielding calls and resume after RPC, and teardown/unregister paths use blocking release/unregister calls.

## Dependencies
It depends on `linux/arm_ffa.h` and shared OP-TEE message layout definitions used by the FF-A transport.

## Integration Points
`ffa_abi.c` includes this header for all FF-A service IDs and capability bits. It is also a synchronization contract with OP-TEE secure-world code.

## Risks
Register assignments are ABI, not local implementation detail. Changing IDs, capability bits, or return-code meanings breaks interoperability with secure world. The `OPTEE_FFA_SEC_CAP_ARG_OFFSET` bit controls whether non-zero argument offsets are legal, so misinterpreting it can make calls fail with invalid-parameter errors.

## Test/Build Signals
Build signals are limited to macro availability. Runtime signals are successful FF-A API version checks, expected capability bits, valid yielding call/resume behavior, async notification enablement, and correct shared/protected memory release calls.
