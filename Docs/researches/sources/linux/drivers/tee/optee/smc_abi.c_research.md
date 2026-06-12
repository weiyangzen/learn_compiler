# Research: sources/linux/drivers/tee/optee/smc_abi.c

## Purpose
`smc_abi.c` implements OP-TEE communication over raw SMCCC SMC/HVC calls. It handles parameter conversion, dynamic and static shared-memory setup, SHM registration, RPC loops, async notification interrupts, protected-memory setup, optional insecure firmware loading, platform probe/remove, and SMC ABI registration.

## Important APIs/Data Structures
Important functions include `optee_smc_do_call_with_arg()`, `optee_shm_register()`, `optee_shm_unregister()`, `optee_config_shm_memremap()`, `optee_smc_notif_init_irq()`, `optee_probe()`, `optee_smc_abi_register()`, and `optee_smc_abi_unregister()`. It defines `optee_clnt_ops`, `optee_supp_ops`, and SMC `optee_ops`. It uses `struct optee_rpc_param`, `struct optee_call_ctx`, SMCCC result unions, non-contiguous page lists, and optional per-CPU notification state.

## Control Flow
Probe reads the device `method` property to choose SMC or HVC, optionally loads OP-TEE firmware, validates API UID/revision, exchanges capabilities, chooses dynamic SHM or reserved static SHM, creates client and supplicant TEE devices, initializes queues/supplicant/cache/RPMB state, opens an internal context, initializes notifications, protected memory, SHM cache behavior, TA enumeration, and RPMB notifiers. Normal calls build SMCCC registers for physical, RPC-arg, or registered-arg calls, loop while secure world returns thread-limit or RPC, handle RPC locally or through supplicant, then finalize temporary page lists and wake waiters.

## Dependencies
It depends on ARM SMCCC, platform/OF device APIs, IRQ and CPU hotplug helpers, firmware loading when configured, TEE core, RPMB, workqueues, memory remap APIs, OP-TEE SMC/message/RPC headers, tracepoints, and common OP-TEE helpers.

## Integration Points
`core.c` registers this platform driver. Device tree nodes compatible with `linaro,optee-tz` bind here. Common call/session/RPC/supplicant/protected-memory/device code is reused through `struct optee_ops` and shared helpers.

## Risks
Probe and teardown ordering is complex; failures must unwind registered devices, SHM cache, IRQs, contexts, pools, and remapped memory. RPC resume registers must be preserved across calls. Static SHM must be normal cached and page aligned. Optional insecure image loading has explicit security risk. Async notification IRQs can be shared per-device or per-CPU and require different cleanup paths.

## Test/Build Signals
Signals include DT match and conduit selection, API UID/revision success, capability exchange, dynamic or reserved SHM initialization, SMC/HVC call tracepoints, RPC alloc/free/cmd handling, thread-limit waiting, async notification IRQ delivery, protected-memory heap registration, TA device enumeration, clean shutdown/cache disable, and platform driver unregister.
