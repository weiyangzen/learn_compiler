# Research: sources/linux/drivers/firmware/broadcom/tee_bnxt_fw.c

## Purpose
This file implements a Broadcom BNXT firmware manager on the TEE client bus. It opens an OP-TEE context/session to a BNXT trusted application, exports a firmware fastboot request, and exports a coredump copy helper that retrieves coredump data through shared memory.

## Important APIs/Data Structures
- `tee_bnxt_fw_load()` invokes trusted application command `TA_CMD_BNXT_FASTBOOT`.
- `tee_bnxt_copy_coredump()` invokes `TA_CMD_BNXT_COPY_COREDUMP` repeatedly to copy a requested range into a caller buffer.
- `struct tee_bnxt_fw_private` stores the device, TEE context, session id, and a 4 MiB shared-memory pool.
- `prepare_args()` initializes `tee_ioctl_invoke_arg` and a four-entry `tee_param` array for each command.
- `tee_bnxt_fw_probe()`, `tee_bnxt_fw_remove()`, and `tee_bnxt_fw_shutdown()` manage the TEE session and shared memory.

## Control Flow
The module registers a `tee_client_driver` with a fixed UUID. Probe opens an OP-TEE context using `optee_ctx_match()`, opens a public-login session to the TA UUID supplied by the TEE device id, stores the session and device pointer, and allocates a kernel shared-memory buffer of `MAX_SHM_MEM_SZ`.

`tee_bnxt_fw_load()` checks that a context exists, prepares a fastboot invoke with no extra parameters, calls `tee_client_invoke_func()`, and reports failures as `-EINVAL` if either the TEE call failed or the TA returned an error.

`tee_bnxt_copy_coredump()` chunks the requested size into at most the shared-memory size. For each chunk it sets offset and size in value parameter 1, invokes the copy command, maps the shared-memory VA with `tee_shm_get_va()`, copies the bytes to the caller buffer, and advances buffer, offset, and remaining length.

Remove and shutdown both free the shared-memory object, close the session and context, and clear `pvt_data.ctx`.

## Dependencies
The file depends on the Linux TEE client API, OP-TEE implementation id matching, UUID helpers, module infrastructure, kernel memory helpers, and the exported public header `linux/firmware/broadcom/tee_bnxt_fw.h`.

## Integration Points
Consumers link to the exported `tee_bnxt_fw_load()` and `tee_bnxt_copy_coredump()` symbols. The firmware manager appears as a TEE client device matching the BNXT TA UUID. It relies on a trusted application implementing command numbers 0 and 3 with the parameter contract documented in the enum comments.

## Risks
`pvt_data` is a singleton, so multiple matching TEE devices would overwrite global state. The exported helpers have no explicit serialization around session use or shared-memory reuse, so concurrent consumers could race. Both remove and shutdown perform the same cleanup without checking whether cleanup already occurred. `tee_bnxt_copy_coredump()` assumes the TA writes exactly the requested chunk into shared memory and returns `-EINVAL` for all TA failures, losing detailed TEE errors. Pointer arithmetic on `void *buf` depends on compiler extensions common in kernel code.

## Test/Build Signals
Build is controlled by `CONFIG_TEE_BNXT_FW`. Probe success requires an OP-TEE context, matching TA UUID, successful session open, and shared-memory allocation. Runtime validation should cover `tee_bnxt_fw_load()` success/failure, coredump sizes smaller and larger than 4 MiB, offset advancement across chunks, TA error propagation, and cleanup through both remove and shutdown.
