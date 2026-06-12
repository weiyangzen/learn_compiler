# Research: sources/linux/drivers/tee/optee/optee_private.h

## Purpose
`optee_private.h` is the internal OP-TEE driver contract. It defines shared state structures, error constants, transport abstraction callbacks, helper inlines, and prototypes used by common, SMC, FF-A, RPC, supplicant, notification, protected-memory, and device-enumeration code.

## Important APIs/Data Structures
Core types include `struct optee`, `struct optee_ops`, `struct optee_call_queue`, `struct optee_notif`, `struct optee_supp`, `struct optee_smc`, `struct optee_ffa`, `struct optee_revision`, `struct optee_session`, `struct optee_context_data`, `struct optee_rpc_param`, and `struct optee_call_ctx`. Inline helpers convert value parameters and split/join 64-bit register pairs.

## Control Flow
This header has no direct runtime flow. It defines the function-pointer path where common call handling uses `optee->ops` to enter secure world and convert parameters, while ABI-specific files provide the implementations.

## Dependencies
It depends on SMCCC, notifier, rhashtable, RPMB, semaphore, TEE core, and `optee_msg.h`. Individual prototypes assume availability of TEE, RPMB, FF-A, protected-memory, and supplicant subsystems when the corresponding implementation is built.

## Integration Points
Every OP-TEE source file in this group includes or relies on this header. It is the main integration layer between common TEE callbacks in `call.c`/`core.c` and ABI implementations in `smc_abi.c`/`ffa_abi.c`.

## Risks
Changing shared structures affects both transports and all teardown paths. `struct optee_ops` must remain complete for features like protected memory; a NULL or mismatched transport operation can fail common code at runtime. The `struct optee` union requires transport-specific fields to be used only on the active ABI path.

## Test/Build Signals
Build signals are cross-object prototype agreement and successful linkage of both ABI implementations. Runtime signals include correct driver data retrieval, revision sysfs reporting, session list management, RPC/supplicant operation, notification delivery, and ABI registration/unregistration.
