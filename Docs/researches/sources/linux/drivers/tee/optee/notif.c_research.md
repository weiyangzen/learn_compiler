# Research: sources/linux/drivers/tee/optee/notif.c

## Purpose
`notif.c` implements OP-TEE asynchronous and synchronous notification wait/send state in normal world. It lets secure world block on values, wake waiters, or remember posted values until a waiter appears.

## Important APIs/Data Structures
The public APIs are `optee_notif_init()`, `optee_notif_uninit()`, `optee_notif_wait()`, and `optee_notif_send()`. Local `struct notif_entry` stores a key, completion, and list node. `struct optee_notif` owns a spinlock, waiter list, bitmap of already-posted keys, and maximum key.

## Control Flow
Wait validates the key, allocates a waiter, and takes the notification spinlock. If the key bit is already set, it clears the bit and returns immediately. If another waiter already uses the key, it returns `-EBUSY`. Otherwise it queues the waiter, drops the lock while waiting with optional timeout, then removes the waiter. Send validates the key, completes a matching waiter if present, or sets the bitmap bit for a future waiter.

## Dependencies
It depends on Linux completions, bitmaps, spinlocks, lists, and OP-TEE state in `struct optee`.

## Integration Points
`rpc.c` uses it for `OPTEE_RPC_CMD_NOTIFICATION`. `smc_abi.c` and `ffa_abi.c` route interrupt/FF-A notification values to `optee_notif_send()`, and initialize/uninitialize the notification state during ABI probe/remove.

## Risks
Only one waiter per key is allowed; duplicate waits are treated as programming errors. Bitmap allocation uses `max_key` bits while callers accept `key <= max_key`, so boundary changes require care. Timeout is reported to RPC as `TEE_ERROR_TIMEOUT`, while other errors become bad-parameter style failures.

## Test/Build Signals
Runtime tests should cover immediate receive of pre-posted keys, blocking wait plus send, timeout behavior, duplicate waiter rejection, out-of-range key rejection, and notification cleanup during OP-TEE removal.
