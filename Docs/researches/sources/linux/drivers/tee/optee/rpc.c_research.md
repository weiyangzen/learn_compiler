# Research: sources/linux/drivers/tee/optee/rpc.c

## Purpose
`rpc.c` handles OP-TEE RPC commands issued by secure world during a TEE call. It services time, notification, sleep, optional I2C, supplicant forwarding, shared memory through supplicant helpers, and in-kernel RPMB routing when supported.

## Important APIs/Data Structures
The main exported APIs are `optee_rpc_cmd()`, `optee_rpc_cmd_alloc_suppl()`, and `optee_rpc_cmd_free_suppl()`. Internal handlers cover `GET_TIME`, `NOTIFICATION`, `SUSPEND`, `I2C_TRANSFER`, RPMB probe reset/next/frames, and generic supplicant commands. It uses `struct optee_msg_arg`, `struct tee_param`, `struct rpmb_dev`, and `struct i2c_msg`.

## Control Flow
`optee_rpc_cmd()` switches on `arg->cmd`. Simple commands fill return values directly. I2C converts OP-TEE params to TEE params, validates attributes, gets an adapter, performs one transfer, and converts output params back. Supplicant commands convert params and block in `optee_supp_thrd_req()`. RPMB commands either use in-kernel RPMB discovery/routing if `optee->in_kernel_rpmb_routing` is true or fall back to supplicant.

## Dependencies
It depends on OP-TEE message/RPC definitions, common conversion callbacks in `optee->ops`, Linux timekeeping, completions via notification helpers, optional I2C, RPMB subsystem, tee-supplicant synchronization, and TEE shared-memory helpers.

## Integration Points
Both SMC and FF-A ABI files call `optee_rpc_cmd()` for non-transport-specific RPC. `supp.c` implements the userspace supplicant handoff. `notif.c` implements notification wait/send. `core.c` exposes RPMB routing state through sysfs.

## Risks
RPC handlers must validate parameter counts and attributes because secure world controls the request. I2C RPC accesses kernel I2C adapters using secure-world-provided bus/address/length values. Supplicant requests can block and are killable only at the waiting thread level. RPMB routing holds a current `rpmb_dev` pointer and must manage references across probe/reset/frame operations.

## Test/Build Signals
Runtime signals include correct wall-clock values, notification wake/timeout behavior, sleep returning after requested delay, optional I2C transfer status, supplicant round-trips, RPMB probe iteration and frame routing, and fallback to supplicant when in-kernel RPMB routing is unavailable.
