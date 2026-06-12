# Research: sources/linux/drivers/tee/optee/call.c

## Purpose
`call.c` implements OP-TEE's transport-independent TEE operation logic: secure-world thread queuing, shared argument buffer caching, open/close/invoke/cancel commands, session tracking, memory type validation, and simple driver commands for bottom halves and async notification shutdown.

## Important APIs/Data Structures
Important APIs include `optee_cq_*()` for secure-thread admission, `optee_get_msg_arg()`/`optee_free_msg_arg()` for cached `struct optee_msg_arg` allocation, `optee_open_session()`, `optee_close_session()`, `optee_invoke_func()`, `optee_cancel_req()`, `optee_system_session()`, `optee_check_mem_type()`, `optee_do_bottom_half()`, and `optee_stop_async_notif()`. Local `struct optee_shm_arg_entry` stores a shared-memory page plus a bitmap of argument slots.

## Control Flow
TEE callbacks allocate a message argument, fill an OP-TEE command, convert user `struct tee_param` values through `optee->ops`, call `optee->ops->do_call_with_arg()`, convert output parameters back, and free the argument slot. Open session prepends two meta parameters with TA UUID and client identity, then adds the returned session to the context list. Invoke and cancel first validate the session list. The call queue reserves secure-world threads, gives priority to system sessions when needed, waits on completions under contention, and wakes another waiter as calls finish.

## Dependencies
It depends on `optee_private.h`, `optee_msg.h`, Linux TEE core allocation helpers, architecture-specific page attributes for ARM/ARM64 memory-type checks, completion/mutex/list primitives, and ABI-specific `struct optee_ops`.

## Integration Points
`smc_abi.c` and `ffa_abi.c` install the ABI-specific conversion and call functions used here. `core.c` calls `optee_release_helper()` against sessions created here. `protmem.c`, SMC, and FF-A code also reuse `optee_get_msg_arg()`.

## Risks
Argument cache sizing depends on `optee->rpc_param_count`; incorrect sizing corrupts the adjacent RPC argument space. System-session accounting reserves secure threads and can starve or deadlock if increments/decrements become unbalanced. Memory-type validation is architecture-specific and rejects non-normal user mappings. Output conversion failures after a successful open trigger a best-effort close to avoid leaked secure sessions.

## Test/Build Signals
Build requires ARM or ARM64 page attribute definitions. Runtime tests should stress concurrent invokes, thread-limit returns, system session promotion, max parameter enforcement, memref-null behavior, open failure cleanup, cancellation, and argument cache reuse/uninit warnings.
