# Research: sources/linux/drivers/tee/optee/supp.c

## Purpose
`supp.c` synchronizes RPC requests between OP-TEE kernel code and the privileged tee-supplicant userspace process. It queues requests from secure-world call paths, lets supplicant receive them, and returns supplicant responses to the blocked requester.

## Important APIs/Data Structures
The main APIs are `optee_supp_init()`, `optee_supp_uninit()`, `optee_supp_release()`, `optee_supp_thrd_req()`, `optee_supp_recv()`, and `optee_supp_send()`. Local `struct optee_supp_req` stores a queued or active request, parameters, return value, queue flag, and completion. `struct optee_supp` owns a request list, IDR for active requests, single synchronous `req_id`, supplicant context, mutex, and completion.

## Control Flow
A kernel RPC caller allocates a request, queues it, signals `reqs_c`, and waits killably for completion. Supplicant `recv` validates placeholder params, pops a request, assigns an ID, optionally returns a meta parameter for async processing, copies request params to userspace-facing params, and returns the function ID. Supplicant `send` finds the request by meta ID or synchronous `req_id`, copies output values/sizes back to the original params, stores the return code, and completes the requester. Release aborts queued and active requests with communication errors.

## Dependencies
It depends on TEE core parameter/shared-memory semantics, Linux IDR, completions, mutexes, lists, and the single supplicant context managed in `core.c`.

## Integration Points
`rpc.c` forwards unsupported or userspace-backed RPC commands to `optee_supp_thrd_req()`. Client device operations in SMC and FF-A ABI files expose `supp_recv` and `supp_send` on privileged supplicant TEE devices.

## Risks
Supplicant must not mix synchronous and asynchronous request modes; the code enforces this with `req_id` and meta parameters. Incorrect memref reference handling in `supp_check_recv_params()` can leak or over-drop shared memory references. If supplicant exits, queued and active requests must be completed or callers can block indefinitely.

## Test/Build Signals
Runtime signals include single supplicant open, blocking `supp_recv` until a request arrives, async meta-ID round-trips, synchronous request handling without meta params, killable requester waits, aborted requests on supplicant release, and correct propagation of output values and memref sizes.
