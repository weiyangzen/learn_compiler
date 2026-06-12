# Research: sources/linux/drivers/tee/optee/ffa_abi.c

## Purpose
`ffa_abi.c` implements the OP-TEE transport over Arm FF-A. It handles FF-A shared-memory registration, FMEM parameter conversion, yielding direct calls with RPC handling, async notifications, protected-memory lending/reclaim, FF-A feature discovery, and FF-A driver probe/remove.

## Important APIs/Data Structures
Important structures are `struct shm_rhash` for FF-A global-handle lookup and the `struct optee_ffa` fields embedded in `struct optee`. Important callbacks are `optee_ffa_shm_register()`, `optee_ffa_shm_unregister()`, `optee_ffa_do_call_with_arg()`, `optee_ffa_to_msg_param()`, `optee_ffa_from_msg_param()`, `optee_ffa_lend_protmem()`, `optee_ffa_reclaim_protmem()`, and the FF-A `optee_ffa_driver`.

## Control Flow
Probe verifies FF-A API version, exchanges capabilities, reads OP-TEE revision, allocates a page-based SHM pool, creates client and supplicant TEE devices, initializes the global-handle rhashtable, opens an internal context, initializes notifications, optionally enables FF-A async notifications and protected memory, enumerates TA devices, and registers RPMB notifiers. Normal calls pass an FF-A memory handle and argument offset to `OPTEE_FFA_YIELDING_CALL_WITH_ARG`; when secure world returns RPC, the driver handles SHM alloc/free directly or delegates to common RPC, then resumes with `OPTEE_FFA_YIELDING_CALL_RESUME`.

## Dependencies
It depends on the Arm FF-A bus and message/memory/notifier ops, Linux rhashtable, scatterlist helpers, OP-TEE message and RPC command definitions, common OP-TEE core helpers, RPMB reachability, and TEE shared-memory helpers.

## Integration Points
`core.c` calls `optee_ffa_abi_register()`. `optee_private.h` abstracts this file through `struct optee_ops`. `rpc.c`, `supp.c`, `protmem.c`, `device.c`, and `notif.c` provide common services used by the FF-A path.

## Risks
FF-A global handle tracking must stay synchronized with memory share/reclaim or FMEM parameters resolve to stale `tee_shm` objects. Async notification setup scans IDs and must relinquish the selected ID on errors/removal. Protected memory has a two-phase lend plus OP-TEE assign flow; failures must release both secure-world and FF-A state. Probe error unwinding spans registered devices, rhashtable, contexts, workqueues, and pools.

## Test/Build Signals
Signals include FF-A device match on OP-TEE UUID, compatible version/capability exchange, registered `optee-ffa-clnt` and `optee-ffa-supp` devices, successful `memory_share()` and `memory_reclaim()` for SHM, RPC resume loops under secure-world callbacks, async notification delivery, protected DMA heap registration when advertised, and clean `ffa_unregister()` removal.
