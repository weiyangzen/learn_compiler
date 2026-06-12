# Research: sources/linux/drivers/char/tpm/tpm_vtpm_proxy.c

## Purpose
- Implements the vTPM proxy framework that creates a kernel TPM chip paired with a user-space "server side" file descriptor.
- Lets a privileged process emulate TPM behavior for normal TPM clients through `/dev/vtpmx` and dynamically created `/dev/tpm*` devices.

## Important APIs and Data Structures
- `struct proxy_dev` stores the TPM chip, flags, waitqueue, buffer lock, server-state flags, request/response lengths, shared TPM buffer, and startup work item.
- `vtpm_proxy_fops_read()`, `write()`, `poll()`, and `release()` implement the server-side anonymous file contract.
- `vtpm_proxy_tpm_op_send()` and `vtpm_proxy_tpm_op_recv()` are the TPM class ops that move commands and responses through the shared buffer.
- `vtpm_proxy_request_locality()` issues an internal TPM command over the proxy channel to set locality.
- `vtpmx_ioc_new_dev()` handles `VTPM_PROXY_IOC_NEW_DEV` on `/dev/vtpmx`.

## Control Flow
- Module init creates a workqueue and registers the misc device `/dev/vtpmx`.
- A privileged ioctl allocates `proxy_dev`, allocates a TPM chip, creates an anonymous server-side file descriptor, marks the chip TPM 2.0 if requested, and queues startup work.
- The work item calls `tpm_chip_register()`, making the new `/dev/tpm*` visible; afterward, client TPM commands are copied into `proxy_dev->buffer`, and the server-side process reads them and writes back the response.
- Server-side close tears down the chip, wakes waiters, flushes startup work if needed, and deletes the proxy device.

## Dependencies
- Depends on misc devices, anon inodes, poll, waitqueues, the TPM core, and the uapi vTPM proxy definitions.
- No hardware bus is involved; the transport boundary is user space.

## Integration Points
- Exposes `/dev/vtpmx` as the control plane and creates standard TPM chips as the data plane.
- Uses standard `tpm_class_ops`, so existing TPM clients interact with the proxy-created chip exactly like a normal TPM.
- Blocks direct user-space injection of locality-setting commands by recognizing them as driver-private operations.

## Risks
- The design is highly stateful: `STATE_OPENED_FLAG`, `STATE_WAIT_RESPONSE_FLAG`, `STATE_REGISTERED_FLAG`, and `STATE_DRIVER_COMMAND` must stay coherent across user and kernel threads.
- Startup is asynchronous; if the server side closes during registration, the work-stop path must unwind correctly.
- A malicious or buggy server process can stall clients indefinitely by not answering requests.

## Test/Build Signals
- Build signal: misc-device registration and module init/exit hooks.
- Runtime signal: successful ioctl returns a server-side FD plus major/minor/tpm number, and a corresponding TPM device should appear.
- Fault signal: `-EPIPE`, `-EIO`, or permission failures from the server-side file or `/dev/vtpmx` ioctl show the main control-path failures.
